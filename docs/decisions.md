# Стек и решения (decisions)

Этот документ фиксирует **утверждённый стек** и принятые решения. Изменения вносятся только через обсуждение и редактирование этого файла. Агенты НЕ добавляют зависимости вне секции Approved stack без объяснения «почему» в этом же документе.

## Approved stack

| Area | Package/Tool | Why |
|------|--------------|-----|
| Рантайм | `nginx:alpine` | Раздача статики Swagger UI + `openAPI.yaml` на порту 8080; минимальная поверхность атаки, нет рантайм-приложения (см. [`architecture.md`](./architecture.md)) |
| Swagger UI | `swagger-ui-dist` `5.32.12` | Статические ассеты Swagger UI; только на этапе сборки, переопределяется через build arg `SWAGGER_UI_VERSION` |
| Build stage | `node:24-alpine` | Загрузка `swagger-ui-dist` (npm-пакет) в Stage 1 multi-stage build; Node 24 — текущий LTS (Node 20 EOL апрель 2026) |
| Сборка | Docker multi-stage | Прод-образ не содержит Node.js runtime — только nginx (см. [`architecture.md`](./architecture.md)) |
| TLS/прокси | Traefik `v3.4` | Реверс-прокси, автосертификаты Let's Encrypt (ACME httpChallenge), HTTP→HTTPS redirect |
| Супервизор | systemd | Процессный супервизор для одного контейнера: `Restart=always`, авто-старт, журнал |
| Сборка образов | Docker buildx (билдер `slovo-constrained`) | Ресурсные лимиты (1g, cpu-quota 80000), чтобы сборка не «съедала» VPS |
| Валидация YAML | `js-yaml` `^4.1.0` | `npm run validate:openapi` — парсинг `openAPI.yaml` как YAML (exit 1 при ошибке) |
| Git-хуки | `husky` `^9.1.7` | Запуск `pre-commit` (`validate:openapi`) и `commit-msg` (DCO + commitlint) на каждый коммит |
| Commit-конвенция | `@commitlint/cli` `^21.2.3` + `@commitlint/config-conventional` `^21.2.3` | Machine-enforced проверка conventional-типов, заголовка ≤ 100 и signoff в `.husky/commit-msg`; ранее было договорённостью (см. [`conventions.md`](./conventions.md)) |
| Dev-редактор | Swagger Editor v5 (`swaggerapi/swagger-editor:v5.8.4`) | Локальное редактирование `openAPI.yaml` с живой валидацией; только для разработки (`editor/`) |
| CI/CD | Forgejo Actions | CI (валидация) + Release (деплой, Forgejo Release); живёт в репозитории (см. [`ci-cd.md`](./ci-cd.md)) |
| Пакетный менеджер | npm | Установка зависимостей, скрипты (`npm ci`, `npm run ...`) |

## Rejected (and why)

| Proposal | Verdict | Why |
|----------|---------|-----|
| Ansible playbook (прежний `roles/custom/slovo-docs/`) | Отклонено | Заменён Forgejo Actions + `scripts/vps-deploy.sh`. Проще, живёт в репозитории, не требует внешнего инструментария и отдельного контроля версий |
| docker compose для продакшена | Отклонено | systemd даёт лучший процессный супервизор + журнал для одного контейнера; compose не предоставляет `Restart=always` на уровне процесса и авто-старт при загрузке так же естественно |
| Kubernetes | Отклонено | Избыточен для одного статического контейнера на одном VPS |
| Node.js runtime в продакшене | Отклонено | Swagger UI — статический JS, сервер не нужен; nginx достаточно, а образ без Node меньше и безопаснее |

## Other fixed decisions

- **OpenAPI-версия спецификации:** `openAPI.yaml` объявляет `openapi: 3.2.0`.
- **Порт контейнера:** 8080 (nginx, HEALTHCHECK wget на `/`).
- **CORS:** `Access-Control-Allow-Origin "*"` — разрешить фронтенду/мобильному кодогенератору (Orval) забирать спецификацию; методы ограничены `GET, OPTIONS`.
- **CSP `connect-src`:** whitelist `'self' http://localhost:3000 <BACKEND_API_HOSTNAME>` (подставляется из обязательного build-arg `BACKEND_API_HOSTNAME` через плейсхолдер `__BACKEND_API_HOSTNAME__` в `nginx.conf` и `openAPI.yaml`).
- **Скрытые файлы:** `deny all` в nginx.
- **Коммиты:** conventional commits + DCO signoff; заголовок ≤ 100 символов. Проверяется commitlint через `.husky/commit-msg`; trailer `Signed-off-by:` проставляет хук автоматически (`git commit -s` вручную не нужен).
- **Пакетный менеджер:** npm (не yarn).
- **Согласованность версии:** тег `v*` = `package.json` version = `openAPI.yaml` `info.version` (проверяется Release-workflow; `bump-version.mjs` обновляет всё сразу).
- **CI tag guard:** `if: github.ref_type != 'tag'` (некоторые версии Forgejo запускают workflow на теги несмотря на branches-фильтр).
- **`HUSKY: 0` в CI** при `npm ci` — хуки только локально.
- **wait-for-CI через polling** (40×15с), совпадение по префиксу `startswith("CI / validate")` — Forgejo не поддерживает `workflow_run`.
- **Сборка образа в CI, деплой из реестра** — release-воркфлоу собирает образ через общий SSH-билдер и пушит его в контейнер-реестр Forgejo; `vps-deploy.sh` тянет опубликованный тег, поэтому на VPS нет ни исходников, ни сборки.
- **`Wants` (не `Requires`) на `slovo-traefik.service`** — перезапуск Traefik не должен останавливать docs-сервис (баг-фикс 0.1.1).
- **buildx resource limits** (memory 1g, cpu-quota 80000).
- **Security hardening контейнера:** `--cap-drop=ALL`, `--read-only`, tmpfs для /tmp /var/cache/nginx /run, `--memory=64m`, `--user=slovo:slovo` (non-root).
- **Dev-редактор отделён от прод-образа** (`docker-compose.dev.yml`, порт 127.0.0.1:8081, монтирует `openAPI.yaml` read-write).
- **Сущность «Проповедник» (`PreacherEntity`) и связь многие-ко-многим с проповедями** через ассоциативную таблицу `sermon_preacher` (`sermon_id` + `preacher_id`) — по образцу связей covers↔sermon и playlists↔sections. Проповедь НЕ хранит проповедника колонкой; `DELETE /preachers/{id}` расвязывает связи, не трогая проповеди.
- **Поле `artist` в проповедях сохранено** (SermonEntity/CreateSermonDto/UpdateSermonDto) — обратная совместимость клиентов и отображаемое имя; сущность preacher связывается с проповедью по точному совпадению ФИО при миграции данных (Forgejo #165, спека 002).
- **Встроенные массивы `preachers: PreacherEntity[]`** в sermon-объектах (`SermonEntity`, `PlaylistSermon`) — контракт массив из-за M2M, даже если сейчас почти всегда один элемент. Аватарка проповедника — ссылка на сущность covers: в DTO передаётся `coverId` (uuid, nullable), в ответах — проекция `avatar` = `cover.fileUrl`, `null` — клиентская заглушка.
- **Серверные агрегаты плейлиста:** `durationSeconds` (integer, nullable — null, если у части проповедей нет длительности) и уникальные `preachers` в `PlaylistEntity`; пересчитываются на сервере при добавлении/удалении проповеди из плейлиста и при изменении длительности проповеди. Клиенты не считают агрегаты сами.
- **Подсказки проповедников — два механизма:** `GET /sermons/distinct-values` дополнен полем `preachers: PreacherHint[]` (id + avatar; строковый `artists` оставлен для обратной совместимости) и `GET /preachers?search=` по ФИО. Связи проповеди с проповедниками передаются опциональным `preacherIds` в CreateSermonDto/UpdateSermonDto (полная синхронизация M2M при передаче).
- **Новые эндпоинты проповедников** (`/preachers`, `/preachers/{id}`, `/preachers/{id}/sermons`): чтение публичное, мутации — bearer (как у sermons/playlists); пагинация списка проповедей проповедника повторяет `GET /sermons` (keyset take/cursor или оффсетная page/limit).

## Superseded (отменённые решения)

Секция для устаревших решений. Отменённое решение помечается зачёркиванием с объяснением, **не удаляется**:

~~**Ansible playbook** — ранее использовался для деплоя (`roles/custom/slovo-docs/`). Заменён на Forgejo Actions + `scripts/vps-deploy.sh` (см. выше).~~

Сейчас других отменённых решений нет.

## Связанные документы

- [`architecture.md`](./architecture.md) — обоснование ключевых решений.
- [`ci-cd.md`](./ci-cd.md) — как решения применяются в CI/CD.
- [`conventions.md`](./conventions.md) — правила добавления зависимостей и DoD.
