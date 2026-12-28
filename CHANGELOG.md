# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.27.1] - 2026-12-28

### Added

- Add uuid format to preacherIds

### Maintenance

- Note that only bump-version changes openAPI info.version

## [0.27.0] - 2026-12-28

### Added

- Add playlist server aggregates (durationSeconds, preachers) to SectionPlaylist

### Maintenance

- Sync package-lock.json version in bump-version script
- Update packages
- Update researcher and reviewer opencode agents models

## [0.26.1] - 2026-12-28

### Fixed

- Add uuid format to PreacherEntity and PreacherHint ids

## [0.26.0] - 2026-12-28

### Added

- Add Preacher entity to OpenAPI contract (#165)

### Maintenance

- Commit only release files in bump-version script
- Replace pinned ubuntu runs-on with ubuntu-latest

## [0.25.0] - 2026-12-25

### Added

- Add nullable duration to sermon schemas (#165)

## [0.24.7] - 2026-12-15

### Fixed

- Update dependency express to v5

### Maintenance

- Update dependency node-notifier to v12
- Update dependency node to v26
- Update dependency detect-terminal to v3
- Update actions/setup-node action to v7
- Update actions/checkout action to v7
- Update swaggerapi/swagger-editor docker tag to v5.11.3
- Update dependency swagger-ui-dist to v5.36.0
- Update dependency js-yaml to v5.6.0

## [0.24.6] - 2026-12-04

### Maintenance

- Expose the original image dimensions on covers

## [0.24.5] - 2026-12-04

### Maintenance

- Add a sort direction to the covers list

## [0.24.4] - 2026-12-03

### Maintenance

- Add sortable covers (name, upload date, creation date)

## [0.24.3] - 2026-12-03

### Maintenance

- Add a searchable label to the covers contract

## [0.24.2] - 2026-12-03

### Maintenance

- Allow saving a recalculated blurhash and add the linear flag to the covers contract

## [0.24.1] - 2026-12-03

### Maintenance

- Smoother default blurhash components (3x2)

## [0.24.0] - 2026-12-03

### Added

- Add covers contract with server-computed colors and blurhash

### Maintenance

- Bump forgejo runner to ubuntu-26.04

## [0.23.6] - 2026-12-02

### Added

- Live run link in remote job (port from mobile)
- Sync push mirrors before dispatch
- Run Renovate on GitHub-hosted runners
- Run checks on GitHub-hosted runners with local fallback
- Expose artworkBlurhash next to artwork in response schemas

### Maintenance

- Update  dependencies
- Run full verification once as a dedicated final task
- Drop push_mirrors-sync step
- Extend CI wait window for hosted runner queue
- Fix workflow tool
- Use real MCP names in researcher example
- Remove dead exa/kagi MCP references
- Group ci/chore commits under maintenance in bump-version

## [0.23.4] - 2026-11-04

## [0.23.3] - 2026-11-03

## [0.23.2] - 2026-10-26

## [0.23.1] - 2026-10-26

### Fixed

- Restrict youtubeUrl and artwork to http(s)

## [0.23.0] - 2026-10-23

### Added

- Add createdAt to sermon/playlist entities and composite sermon cursor

## [0.22.2] - 2026-10-23

### Fixed

- Bound request payload sizes and normalize url inputs
- Remove presigned stream-url endpoints — bucket is public-read

## [0.22.1] - 2026-10-21

### Added

- Resurrect bothOnAndUnder slide title placement with bottom-stacked semantics

## [0.22.0] - 2026-10-21

### Added

- Resurrect `bothOnAndUnder` slide title placement: title and description are stacked at the bottom of the card, title above the description

## [0.21.2] - 2026-10-10

### Fixed

- Drop admin/moderator bypass from feature-flags semantics

## [0.21.1] - 2026-10-10

### Fixed

- Make GET /feature-flags/me authentication optional

## [0.21.0] - 2026-10-10

### Added

- Add GET feature-flag overrides endpoint

## [0.20.0] - 2026-10-10

### Added

- Add feature flags API endpoints
- Make BACKEND_API_HOSTNAME a required build arg substituted into openAPI.yaml
- Enforce commitlint and DCO auto-sign via commit-msg hook

## [0.19.0] - 2026-10-06

### Added

- Invidious instances management api

## [0.18.3] - 2026-10-05

## [0.18.2] - 2026-10-02

## [0.18.1] - 2026-09-24

### Added

- Add limit param to files orphans endpoint and debt policy rule

## [0.18.0] - 2026-09-24

### Added

- Add sort and order query params to sermons and playlists lists
- Add file-orphan management endpoint
- Notify session when model failover activates
- Profile plugin with adaptive model failover
- Profile plugin with adaptive model failover

### Fixed

- Change reviewer model in opencode profile configs
- Bound failover error-body read to 2KB
- Pin markdown-defined subagents via frontmatter, not registry

## [0.17.0] - 2026-09-15

### Added

- Add .env.example and load it in make prod-build
- Bake BACKEND_API_HOSTNAME into the nginx CSP

### Fixed

- Un-ignore .env.example (caught by the .env.* glob)
- Expose BACKEND_API_HOSTNAME as a make prod-build override

## [0.16.0] - 2026-09-08

### Added

- Prune dangling images and cap buildx cache after deploy

### Changed

- Make vps-deploy.sh verify infra instead of provisioning it

## [0.15.2] - 2026-09-07

## [0.15.1] - 2026-08-17

## [0.15.0] - 2026-08-17

### Added

- Add offset pagination params and users list wrapper

### Changed

- **BREAKING**: `GET /users` now returns `{ users, count }` instead of a bare array

## [0.14.0] - 2026-08-17

### Added

- Allow disjoint verse segments and optional scripture fields

## [0.13.0] - 2026-08-17

### Added

- Allow sermon `verse` to be a list of disjoint segments (ranges and/or single verses) alongside a plain verse and a single range

### Changed

- `chapter` and `verse` are no longer required keys in CreateSermonDto — book-only scripture references are now creatable

## [0.12.0] - 2026-08-17

### Added

- Allow sermon `chapter` to be a range `[from, to]` (mirrors the `verse` tuple) in SermonEntity, PlaylistSermon, CreateSermonDto, UpdateSermonDto

> Note: 0.11.0 was never tagged or deployed — the chapter-range change first ships in v0.12.0.

## [0.11.0] - 2026-08-17

### Added

- Allow sermon `chapter` to be a range `[from, to]` (mirrors the `verse` tuple) in SermonEntity, PlaylistSermon, CreateSermonDto, UpdateSermonDto

## [0.10.0] - 2026-08-16

### Added

- Add search query param to GET /playlists

## [0.9.0] - 2026-08-15

### Added

- Add GET /sermons/distinct-values endpoint (v0.9.0)

## [0.8.1] - 2026-08-15

### Fixed

- Replace legacy nullable:true with 3.1 null-union types

## [0.8.0] - 2026-08-15

### Added

- Add `sectionsIds` to CreatePlaylistDto and UpdatePlaylistDto

## [0.7.2] - 2026-08-14

### Changed

- Upgrade OpenAPI spec to 3.2.0 and reorganize endpoint tags (add Basic tag for /health)

## [0.7.1] - 2026-08-14

### Changed

- Update js-yaml package

## [0.7.0] - 2026-08-14

### Added

- Add POST /auth/logout with refresh-token revocation

## [0.6.2] - 2026-08-14

### Fixed

- Rename Admin API to API

## [0.6.1] - 2026-08-14

### Fixed

- Login — вход в систему, а не в админ-панель

## [0.6.0] - 2026-08-14

### Added

- Add user role (admin/moderator/user) to OpenAPI spec

## [0.5.0] - 2026-08-13

### Added

- Add Users CRUD + change-password endpoints (v0.5.0)

### Fixed

- Remove container name race in docs systemd unit

## [0.4.2] - 2026-08-13

### Changed

- Update Node.js from 20 to 24 in Dockerfile and CI

## [0.4.1] - 2026-08-13

### Fixed

- Align OpenAPI version to 3.0.3 and unify docker image name

## [0.4.0] - 2026-08-12

### Added

- Add optional `search` query param to `GET /sermons`

## [0.3.0] - 2026-08-11

### Added

- Add changelog generation and Forgejo releases

## [0.2.0] - 2026-08-11

### Added

- Auto-provision Traefik on fresh VPS (static config, ACME, systemd service)

### Changed

- Transfer source code via tar+ssh instead of git clone on VPS
- Remove DOCS_REPO variable — runner sends its checkout directly

## [0.1.1] - 2026-08-11

### Added

- Auto-provision slovo user, buildx builder, and Docker networks on fresh VPS
- Auto-install Docker if missing

### Fixed

- Prevent Traefik restarts from stopping the docs service (Requires → Wants)

## [0.1.0] - 2026-08-11

### Added

- Forgejo Actions CI/CD pipeline replacing the Ansible playbook deployment
- CI workflow with OpenAPI YAML validation on push/PR to main
- Release workflow with tag-triggered VPS deployment via SSH
- VPS deployment script (systemd service, Traefik labels, Docker buildx)
- Version bump script for package.json and openAPI.yaml

[0.27.1]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.27.1
[0.27.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.27.0
[0.26.1]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.26.1
[0.26.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.26.0
[0.25.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.25.0
[0.24.7]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.24.7
[0.24.6]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.24.6
[0.24.5]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.24.5
[0.24.4]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.24.4
[0.24.3]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.24.3
[0.24.2]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.24.2
[0.24.1]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.24.1
[0.24.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.24.0
[0.23.6]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.23.6
[0.23.4]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.23.4
[0.23.3]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.23.3
[0.23.2]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.23.2
[0.23.1]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.23.1
[0.23.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.23.0
[0.22.2]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.22.2
[0.22.1]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.22.1
[0.22.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.22.0
[0.21.2]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.21.2
[0.21.1]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.21.1
[0.21.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.21.0
[0.20.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.20.0
[0.19.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.19.0
[0.18.3]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.18.3
[0.18.2]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.18.2
[0.18.1]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.18.1
[0.18.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.18.0
[0.17.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.17.0
[0.16.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.16.0
[0.15.2]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.15.2
[0.15.1]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.15.1
[0.15.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.15.0
[0.14.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.14.0
[0.13.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.13.0
[0.12.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.12.0
[0.11.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.11.0
[0.10.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.10.0
[0.9.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.9.0
[0.8.1]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.8.1
[0.8.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.8.0
[0.7.2]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.7.2
[0.7.1]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.7.1
[0.7.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.7.0
[0.6.2]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.6.2
[0.6.1]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.6.1
[0.6.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.6.0
[0.5.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.5.0
[0.4.2]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.4.2
[0.4.1]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.4.1
[0.4.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.4.0
[0.3.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.3.0
[0.2.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.2.0
[0.1.1]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.1.1
[0.1.0]: https://git.lightnode.ru/Slovo_Propovedi/slovo-propovedi-docs/src/tag/v0.1.0
