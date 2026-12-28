# AGENTS.md

Coding agent instructions for the slovo-propovedi-docs Swagger UI + OpenAPI service.

## Build, Lint, and Deploy Commands

```bash
# List all available targets
make help

# Dev OpenAPI editor (Swagger Editor v5, port 8081)
make dev-up          # Build + start + open in browser (waits until ready)
make dev-down        # Stop and remove the dev editor container
make dev-restart     # Restart (picks up openAPI.yaml changed outside the editor)
make dev-build       # (Re)build the dev editor image without starting
make dev-logs        # Tail dev editor logs
make dev-shell       # Shell inside the running editor container
make dev-open        # Open the editor in the default browser

# Production Swagger UI image (port 8080)
make prod-build      # Build the production image
make prod-up         # Run the production container (detached) → http://localhost:8080
make prod-down       # Stop (and auto-remove) the production container
make prod-logs       # Tail production logs
make clean           # Stop everything (dev + prod)

# OpenAPI validation (also runs via husky pre-commit on every commit)
npm run validate:openapi

# Version bump — updates package.json + openAPI.yaml + CHANGELOG.md,
# commits with signoff (-s) and tags v<version> automatically
npm run bump-version <version|patch|minor|major>

# Direct docker (no Makefile)
docker build -t slovo-propovedi-docs .
docker run --rm -p 8080:8080 slovo-propovedi-docs

# Override the Swagger UI version (default 5.32.12)
make prod-build SWAGGER_UI_VERSION=5.40.0
docker build --build-arg SWAGGER_UI_VERSION=5.40.0 -t slovo-propovedi-docs .
```

**Centralized verification:** full runs are NEVER part of an implementation task and NEVER run in parallel with each other. Agents working on delegated tasks must NOT run project-wide checks on their own (`npm run validate:openapi`). During implementation an agent runs only targeted checks, scoped to what it changed: one `npm run validate:openapi` pass after editing `openAPI.yaml`, not repeated full passes.

The full verification pass runs ONCE as a SEPARATE dedicated task, AFTER all implementation tasks are finished: the orchestrator delegates it as a single task and routes any failures back to the responsible agent. Full runs are never executed concurrently — two concurrent full runs hang the machine (laptop freeze). This holds in single-agent and multi-agent sessions alike.

The husky `pre-commit` hook is exempt: hooks always run — the rule bans agent-initiated duplicate or parallel full runs, not the mandatory hook.

## Mandatory Workflows: SDD, Plan-Implement, TDD

Every non-trivial task runs through a workflow BEFORE implementation. Workflow skills live in `.opencode/skills/<name>/SKILL.md` with a byte-identical mirror in `.claude/skills/` (keep both copies in sync). Spec-driven commands live in `.opencode/commands/speckit.*.md` (mirrored in `.claude/commands/`).

| Situation | Workflow | How |
|-----------|----------|-----|
| New feature, API contract change, cross-cutting change, vague requirements | Spec-Driven Development | `/speckit.specify` → `/speckit.clarify` → `/speckit.plan` → `/speckit.tasks` → `/speckit.taskstoissues` (mirror tasks to the Forgejo board; needs `FORGEJO_TOKEN`) → `/speckit.implement` (`/speckit.constitution` once per repo; `/speckit.analyze` / `/speckit.checklist` when useful) |
| Clear requirements, multi-step change (no spec needed) | Plan → implement | `plan-implement` skill |
| Any bug, red test, unexpected behavior | Debug first | `systematic-debugging` skill |
| Any code/behavior change (inside any workflow) | Test-Driven Development | `tdd` skill (verification-first Mode B when no test runner) |
| Pure refactor (no behavior change) | TDD, suite stays green | `tdd` skill — add a characterization test first if coverage is missing |
| Docs-only change | Verification-first | `tdd` skill Mode B (lint/build/link check as the failing check) |
| Generated code (`api:generate`, prebuild, dependency bumps) | Exempt from the Iron Law | Run the generator, review the diff, run the full verification suite |
| Always, on every task | Minimal diff | `ponytail` skill |
| Before claiming ANY task done | Done-gate | `verification-before-completion` skill |

Rules:

1. Load the workflow skill via the `skill` tool BEFORE writing code and announce it ("Using <skill> to <purpose>"). Spec-level features start with the `/speckit.*` commands instead.
2. No production code without a failing check first (`tdd` Iron Law).
3. Specs, plans and task lists are repo artifacts: spec-kit features live under `specs/<NNN-slug>/`; commit them together with the implementation.
4. Opt-out only when the user explicitly says so ("skip workflow", "just do it") — and name the skip in the completion report.
5. Verification commands for this repo: `npm run validate:openapi`, `bash .opencode/tools/check-skills-sync.sh`.
6. A shortcut with a known limit gets a `shortcut: <what was skipped>, <when to revisit>` comment AND a `docs/debt.md` entry (where the repo keeps a debt ledger).

The `specify` CLI is NOT required at runtime — it is a scaffolder used only to (re)generate `.specify/` templates and the speckit commands. Contributors need only OpenCode/Claude Code + bash.

**Template maintenance (maintainer-only):** refreshing the spec-kit scaffolding (`.specify/` + `speckit.*` commands) to a new spec-kit release is a periodic task for the designated template maintainer — never a routine contributor or agent task. The canonical copy of the workflow skills, speckit commands and this scaffolding lives in **slovo-propovedi-mobile**: make changes there first, verify with `bash .opencode/tools/check-skills-sync.sh`, then propagate copies to the other repos and re-run the check in each. When editing a workflow skill, edit the mobile copy first and re-propagate.

## Project Architecture

This is a **fully static service**: an nginx container that serves the Swagger UI documentation UI and the `openAPI.yaml` specification file. It is **independent** of the admin backend — no Postgres, MinIO, or backend containers are required to run it.

- **Multi-stage Docker build** (`Dockerfile`):
  - **Stage 1** (`node:24-alpine`) downloads `swagger-ui-dist` (default `5.32.12`, overridable via the `SWAGGER_UI_VERSION` build arg) and copies the static assets.
  - **Stage 2** (`nginx:alpine`) serves the static files. **There is no Node.js runtime in the production image** — Swagger UI is pure static JS.
- **Endpoints:** `/` = Swagger UI; `/openAPI.yaml` = raw OpenAPI spec.
- **Dev editor** is a separate compose service (`docker-compose.dev.yml`, port `127.0.0.1:8081`) running the official Swagger Editor v5 with a save-proxy. It is **NOT** part of the production image and must never be deployed. It mounts `openAPI.yaml` read-write.

### Repository layout

```
Dockerfile            # Multi-stage build: swagger-ui-dist + nginx
index.html            # Custom Swagger UI entry page
nginx.conf            # Server config: port 8080, YAML content type, CORS, security headers
openAPI.yaml          # The OpenAPI specification (the only "source of truth" content)
Makefile              # Shortcuts for dev editor + production image
docker-compose.dev.yml# DEV ONLY — dev Swagger Editor (port 8081)
editor/               # Dev editor internals (save-proxy server, patch, package.json)
scripts/              # validate-openapi-yaml.mjs, bump-version.mjs, vps-deploy.sh
.forgejo/workflows/   # CI + Release Forgejo Actions workflows
.husky/pre-commit     # Runs validate:openapi on commit
.husky/commit-msg     # Auto-signs DCO trailer + runs commitlint on commit
commitlint.config.mjs # commitlint rules (conventional types, 100-char header, signoff)
```

## Documentation (docs/)

В папке `docs/` лежит подробная документация сервиса на русском. Это **первоисточник знаний о проекте** для агентов (opencode, Claude Code, Cursor).

### Структура docs/

| Раздел | Назначение |
| --- | --- |
| `docs/README.md` | Карта документации и правила для агентов |
| `docs/architecture.md` | Архитектура «почему» (статический nginx, multi-stage build, dev-редактор) |
| `docs/ci-cd.md` | Forgejo Actions: CI + Release + VPS deploy, «почему такие настройки» |
| `docs/decisions.md` | Принятый стек и отклонённые варианты |
| `docs/conventions.md` | Процессные договорённости (git, AI, ведение docs, DoD) |
| `docs/debt.md` | Технический долг |

### Обязательные правила для агентов

1. **Перед реализацией фичи/фикса** прочитай соответствующие документы в `docs/`:
   - `docs/architecture.md` — при архитектурных решениях;
   - `docs/ci-cd.md` — при изменениях CI/CD, деплоя, workflow;
   - `docs/decisions.md` — перед добавлением новой зависимости;
   - `docs/conventions.md` — перед изменением процесса (git, коммиты, релизы).

2. **При изменении кода** обнови затронутые документы `docs/` **в том же PR/коммите**. Изменение кода без обновления `docs/` считается неполным.

3. **Каждый «срезанный угол»** (TODO, hack, отложенная задача, workaround) → запись в `docs/debt.md` в том же PR. Формат:
   ```
   - [ ] <что не доделано> — <где (пути файлов)> — <когда вернуться/контекст>
   ```
   Комментарий `// TODO(name):` в коде допустим **только** с зеркальной записью в `docs/debt.md`.

4. **Новые зависимости** — только через запись в `docs/decisions.md` (секция Approved stack) с объяснением «почему». Не добавляй пакеты «молча».

5. **Если в `docs/` нет нужной информации** — добавь её, исследовав код, чтобы следующий агент не делал это повторно. Это цель документации.

6. **Технический долг: новую задолженность исправляем сразу, а не записываем.** Когда долг закрыт — **удаляй** его запись из `docs/debt.md`: файл перечисляет только **открытые** долги, закрытые записи удаляются, а не архивируются.

Полные правила ведения docs — в [`docs/README.md`](docs/README.md) и [`docs/conventions.md`](docs/conventions.md). AGENTS.md и docs/ должны оставаться консистентными.

## Code Style Guidelines

Проект — это в основном YAML, shell, nginx-конфиг и маленькие JS-скрипты. Правила стиля:

- **YAML (`openAPI.yaml`):** OpenAPI-спецификация; 2-пробельный отступ. Валидность проверяется `npm run validate:openapi` (js-yaml) на каждом коммите через husky.
- **Shell-скрипты (`scripts/`):** `set -euo pipefail`; комментарии объясняют **почему**, а не что.
- **`nginx.conf`:** инлайн-комментарии по секциям (CORS, security headers, YAML content type, кэш, deny hidden files, SPA fallback).
- **JS-скрипты (`.mjs`):** ESM (`import`); консистентный стиль. `scripts/validate-openapi-yaml.mjs` использует двойные кавычки, `scripts/bump-version.mjs` — одинарные без точек с запятой; сохраняй стиль существующего файла.
- **Все инлайн-комментарии должны объяснять WHY, а не WHAT.**

## Git Hooks

Husky запускает два хука: `pre-commit` (валидация спецификации) и `commit-msg` (DCO + commitlint).

**`pre-commit`** прогоняет `npm run validate:openapi` — блокирует коммит, если `openAPI.yaml` не валидный YAML:

```bash
# .husky/pre-commit
npm run validate:openapi
```

**`commit-msg`** сначала автоматически проставляет trailer `Signed-off-by: <user.name> <user.email>` (удаляя старый и добавляя корректный разделитель-пустую строку), затем проверяет сообщение через commitlint:

```bash
# .husky/commit-msg
npx --no-install commitlint --edit "$1"
```

commitlint (конфиг `commitlint.config.mjs`) machine-enforced проверяет conventional-типы, длину заголовка ≤ 100 и наличие `Signed-off-by:`. Обойти оба хука можно флагом `--no-verify` — не рекомендуется (см. [`docs/conventions.md`](docs/conventions.md)).

В CI переменная окружения `HUSKY: 0` отключает установку husky-хуков (хуки нужны только локально).

## Commit Convention

Conventional commits с типами:

- `feat` - New feature
- `fix` - Bug fix
- `refactor` - Code change without feature/fix
- `test` - Adding/modifying tests
- `docs` - Documentation only
- `style` - Formatting only
- `chore` - Maintenance tasks
- `build` - Build system changes
- `ci` - CI configuration changes
- `perf` - Performance improvements
- `revert` - Reverting changes

**Conventional Commits покрывают весь диапазон изменений, а не только `docs:`.** Репозиторий содержит собственные фичи и конфигурацию, поэтому тип выбирается по сути изменения: добавление эндпоинта в `openAPI.yaml` — `feat`, исправление спецификации — `fix`, изменения скриптов/инструментов — `chore`/`build`, правки CI — `ci`. `docs:` зарезервирован строго за изменениями, которые касаются **только документации** (README, `docs/`, комментарии) и не трогают спецификацию или код.

**Signoff (DCO) обязателен:** `git commit -s`. Максимальная длина заголовка — 100 символов. Оба правила machine-enforced через commitlint в `.husky/commit-msg` (trailer `Signed-off-by:` при этом проставляется хуком автоматически, вручную `-s` не нужен).

## Key Dependencies

| Пакет/инструмент | Назначение | Когда |
|------------------|------------|-------|
| `swagger-ui-dist` (`5.32.12`) | Статические ассеты Swagger UI | Только на этапе сборки (build-time), переопределяется через build arg |
| `nginx:alpine` | Рантайм: раздача статики на порту 8080 | Рантайм (prod) |
| `js-yaml` (`^5.4.3`) | Валидация YAML в `validate:openapi` | Dev-инструмент |
| `husky` (`^9.1.7`) | Git-хуки (`pre-commit`, `commit-msg`) | Dev-инструмент |
| `@commitlint/cli` (`^21.2.3`) | Проверка conventional-коммитов в `.husky/commit-msg` | Dev-инструмент |
| `@commitlint/config-conventional` (`^21.2.3`) | Базовый набор правил conventional commits для commitlint | Dev-инструмент |
| Swagger Editor v5 (`editor/`) | Dev-редактор для `openAPI.yaml` | Только для разработки (`docker-compose.dev.yml`) |

## Package Manager

**IMPORTANT:** проект использует **npm**. Не используй yarn:
- Установка зависимостей: `npm ci` / `npm install`
- Добавление пакетов: `npm install <package>` / `npm install -D <package>`
- Запуск скриптов: `npm run <script>`

## Gotchas

1. **В прод-образе НЕТ Node.js рантайма.** `swagger-ui-dist` — это статический JS, копируется в Stage 1 и раздаётся nginx в Stage 2. Не добавляй серверную логику — её негде запускать.
2. **Dev-редактор монтирует `openAPI.yaml` read-write, прод — read-only.** Изменения через редактор сохраняются на диск; в проде контейнер отдаёт только зашитый в образ файл.
3. **`bump-version.mjs` коммитит (`git commit -s`) И создаёт тег (`git tag -a`) автоматически.** Скрипт коммитит только четыре релизных файла (`package.json`, `package-lock.json`, `openAPI.yaml`, `CHANGELOG.md`), поэтому посторонние изменения в коммит не попадают; перед запуском стоит проверить `git status`, чтобы не закоммитить полу-готовые правки самих релизных файлов; после — запуши вручную: `git push --tags origin main`. Скрипт также верифицирует, что тег реально создан (`git tag -a` иногда выходит с 0, но не создаёт ref).
4. **`openAPI.yaml` `info.version` должна совпадать с `package.json` version.** Release-workflow проверяет это (тег vs `package.json`). Скрипт `bump-version.mjs` обновляет оба места. **Версию `openAPI.yaml` меняет только релизный процесс `bump-version` пользователя — при правках спецификации `info.version` не трогать.**
5. **Некоторые версии Forgejo запускают CI-workflow и на push тегов** несмотря на фильтр `branches: [main]` — поэтому в `ci.yml` стоит явный guard `if: github.ref_type != 'tag'`.
6. **commitlint включён через `.husky/commit-msg`** — conventional-типы, заголовок ≤ 100 символов и trailer `Signed-off-by:` проверяются машиной; сам trailer автоматически проставляет хук (`git commit -s` вручную не нужен). Обойти можно `--no-verify` (не рекомендуется, см. [`docs/conventions.md`](docs/conventions.md)).
