# Текущий процесс релиза (as-is)

Проверено 2026-12-28 по локальным клонам `~/projects/TU/*`, их `.gitlab-ci.yml`,
CHANGELOG и регламентам `fe-docs` / `fe/ci` v1. Этот документ — factual-база для
автоматизации: автоматика должна воспроизводить процесс, включая его ловушки.

## Два разных прод-контура

### Контур A — `tusoft/goods-manager` (evotorerp), app.tusoft.ru

Самостоятельное SPA (не оболочка), свой прод-процесс на тегах:

- Рабочая ветка — `develop` (ветка `development` тоже существует, но релизные
  теги живут на `develop`: `v2.18.3` — ancestor `origin/develop`).
- CHANGELOG с секцией `[Unreleased]`, версия в `package.json` (на 2026-12-28 — 2.18.3).
- CI включает `fe/ci` v1 `.template.yml` + `ai/auto-review` + локальный
  `.gitlab-ci.unit.yml` (Jest unit/component — gate для MR/push) + ночные e2e
  (Playwright, секции stable/flaky).
- Прод-выпуск: тег `v*` → джоба `build` → **manual** `deploy:prod`
  (`allow_failure: false`) → `notify:prod` (Telegram, шаблон `.telegram-notify-job`).
- Деплой — S3 (`deploy/s3-deploy.sh`): сначала хешированные ассеты `static/`,
  затем архив версии `_versions/vX.Y.Z/`, затем корневые HTML («version pointer»).
  Откат — `rollback:prod` (manual, переменная `ROLLBACK_VERSION`, правило на `develop`),
  перезаписывает корневые HTML копией из `_versions/`.
- Прод-URL для e2e: `https://app.tusoft.ru/` (`PROD_BASE_URL`).

### Контур B — оболочки `fe/core-tudocs` и `fe/core-goods-manager-external`

Прод-конвейер `fe/ci` v1 (авторитетный источник — README и `.template.yml`
репозитория `fe/ci`, ветка `v1`):

- Рабочая ветка — `development`, прод-ветка — защищённая `prod/v1`.
- Релиз модуля: закрыть `[Unreleased]` → bump → коммит `chore: release vX.Y.Z`
  в `development` → push → MR `development → prod/v1` (без сквоша, без удаления
  ветки) → merge → annotated-тег `vX.Y.Z`.
- Merge-метод проверять по `merge_method` проекта: у `app-*` и (с 2026-12-15)
  `core-goods-manager-external` — fast-forward; тег ставится на голову `prod/v1`,
  сверенную с релизным коммитом. Скрипт обязан поддерживать и merge-коммиты.
- Тег `vX.Y.Z` приложения запускает tag-pipeline: сборка в S3
  `apps/{name}/{tag}/`, `deploy-prod` обновляет CI/CD-переменные `APP_LINK_*`
  оболочки и порождает trigger-pipeline пересборки оболочки на `prod/v1`.
- У `core-*` джобы `build-prod` по тегу **нет** (правило
  `$CI_COMMIT_TAG && $CI_PROJECT_NAME !~ /^core-/`); оболочка собирается и
  выкладывается **автоматически на ветке `prod/v1`**: `build-prod → deploy-prod →
  smoke-test`. В tag-pipeline core-* остаются `tag-build`, `branch-build`,
  `lint-ci` + manual `rollback-module` / `cleanup-s3`.
- Откат модуля — manual `rollback-module` (`APP_NAME` + `ROLLBACK_VERSION`).

## Состав волн (проверено по `src/variables.ts` оболочек)

| Оболочка | MFE (`APP_LINK_*`) |
|---|---|
| `fe/core-tudocs` | `fe/app-edo`, `fe/app-documents`, `fe/app-account-toolset`, `fe/app-organizations`, `fe/app-counterparties`, `app-rkeeper` (опционально: пустой `APP_LINK_RKEEPER` — модуль не регистрируется) |
| `fe/core-goods-manager-external` | `fe/app-account-toolset`, `fe/app-products`, `fe/app-reports`, `fe/app-counterparties`, `fe/app-documents`, `fe/app-online-trade`, `fe/app-organizations`, `fe/app-edo` |

Объединение app-репозиториев волны (8): `fe/app-account-toolset`,
`fe/app-counterparties`, `fe/app-documents`, `fe/app-edo`, `fe/app-organizations`,
`fe/app-online-trade`, `fe/app-products`, `fe/app-reports`. Общие библиотеки
`@fe/*` (`components`, `stores`, `builder`, …) — предшествующий слой волны;
их участие в ежедневном релизе — открытый вопрос (см. [decisions.md](decisions.md)).

## Порядок волны и известные ловушки

Порядок строго: **библиотеки `@fe/*` → `app-*` → оболочки `core-*`**.

1. **Гонка `APP_LINK_*`** (воспроизведена 2026-12-25): `build-prod` оболочки
   зашивает ссылки на старте сборки, а `deploy-prod` приложения пишет их через
   ~3–5 мин после тега. Merge оболочки в `prod/v1` — только после **success
   `deploy-prod` каждого app-а волны по тегу**; push тегов недостаточно.
   Лечение случившейся гонки — retry `build-prod` в pipeline **ветки** `prod/v1`
   (не tag-pipeline): `deploy-prod`/`smoke-test` не пересоздаются, живой
   `index.html` переключается на новый бандл.
2. **Trigger-цепочка сериализована** (проверено 2026-12-26): каждый `deploy-prod`
   app-а порождает отдельный trigger-pipeline оболочки на `prod/v1` (в волне из
   6 app-ов — 6 на одном merge SHA). `waiting_for_resource` — нормальная очередь
   ресурс-группы, не зависание; cancel/retry не нужны. Итог волны судить по
   **последнему** pipeline цепочки и живому бандлу.
3. **Merge асинхронный**: PUT `/merge_requests/:iid/merge` отвечает 405/409, пока
   head-pipeline MR идёт; это не отказ — опрашивать GET `state`. 8 минут опроса
   может не хватить.
4. **Конфликт с `prod/v1`**: `detailed_merge_status: need_rebase` → стоп без
   rebase, эскалация человеку.
5. **Живой бандл проверять явно**: итог волны — последний trigger-pipeline +
   фактические `APP_LINK_*` в живом `index.html`/бандле оболочки.

## Регламенты и инструменты сегодня

- `~/projects/TU/fe-docs/skills/prepare-release/SKILL.md` — подготовка релиза.
- `~/.qwen/skills/release-prod/SKILL.md` — порт полного прод-выпуска (GitLab REST
  через `GITLAB_TOKEN`, клоны `~/projects/TU/<dir>`); актуализирован 2026-12-25
  под гонку и trigger-цепочку. Оригинал в `fe-docs` в этих частях устарел.
- `fe-docs/kaiten/skills/release-pending-tasks` — отчёт «что в development, но не
  в prod/v1»; `release-prep` — триаж доски Kaiten.
- `fe-docs/deploy/PRODUCTION-DEPLOY-PLAN.md` — архитектура прод-деплоя (S3,
  иммутабельные пути).
- Telegram-уведомления из CI уже есть: шаблон `.telegram-notify-job` в `fe/ci` v1
  (`notify:prod`, `notify:prod-failed` в goods-manager). Бот проекта должен
  сосуществовать с этими уведомлениями, не дублируя их.

## Kaiten

- Трекер: `tusoft.kaiten.ru`, доступ через шлюз `api.easykassa.ru/main-kaiten-mcp/mcp`
  (Bearer + `x-kaiten-url` + `x-kaiten-token`); есть и прямой REST API Kaiten.
- Доска «Релиз» (space 51263), строка «Смержено в develop» — отслеживание
  готовности к релизу.
- Провенанс: записи CHANGELOG содержат номера карточек (`#76624288` и т.п.) —
  это готовая связка коммит → карточка для состава релиза и нотиса.
- Ограничения MCP: комментарий после публикации не редактируется; список
  инструментов в Qwen Code ограничен фильтром. Для сервиса интеграции
  использовать прямой REST API Kaiten, не MCP.

## Доступы (проверено 2026-12-29, M0)

- GitLab REST: токен `GITLAB_TOKEN` (имя «e2e», scope `api` +
  `read/write_repository` и др., действует до 2027-05-31), пользователь `sp`
  (id 61). Уровень доступа — **Maintainer (40)** во всех трёх целевых
  проектах (в `fe/*` — через группу). Защищённые ветки: `develop`
  (goods-manager) и `prod/*` (обе оболочки) — push и merge разрешены
  Maintainers, т.е. токен покрывает всю волну: push рабочих веток, MR/merge,
  теги, play manual-джоб (scope `api`).
- Merge-методы (проверено по API): `tusoft/goods-manager` — `merge`
  (merge-коммит), `fe/core-tudocs` и `fe/core-goods-manager-external` — `ff`.
  Релизный скрипт сверяет `merge_method` проекта, а не имя репо.
- Kaiten: MCP-шлюз работает (пользователь `s_goncharov85`, id 238830).
  Для сервиса — прямой REST или шлюз (Q10); токен сервиса хранится в
  окружении, не в репозитории.
- Telegram: токен бота — создаётся пользователем через BotFather (M0).
- GitHub: SSH под `evilice` работает; HTTPS-credentials и gh-авторизации нет.