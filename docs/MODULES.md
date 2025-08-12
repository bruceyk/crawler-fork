# Modules Index

Import path prefix: `github.com/dreamerjackson/crawler`

- `cmd` – CLI entrypoints (root, `master`, `worker`). Uses Cobra within the binary. See `docs/cli.md`.
- `engine` – core orchestrator: `github.com/dreamerjackson/crawler/engine` (see `docs/engine.md`)
- `spider` – core types: `github.com/dreamerjackson/crawler/spider` (see `docs/spider.md`)
- `limiter` – rate limiting: `github.com/dreamerjackson/crawler/limiter` (see `docs/limiter.md`)
- `log` – logging helpers: `github.com/dreamerjackson/crawler/log` (see `docs/log.md`)
- `proxy` – proxy switcher: `github.com/dreamerjackson/crawler/proxy` (see `docs/proxy.md`)
- `generator` – id utilities: `github.com/dreamerjackson/crawler/generator` (see `docs/generator.md`)
- `extensions` – misc utils: `github.com/dreamerjackson/crawler/extensions` (see `docs/extensions.md`)
- `sqldb` – SQL db helpers: `github.com/dreamerjackson/crawler/sqldb` (see `docs/sqldb.md`)
- `storage/sqlstorage` – storage impl: `github.com/dreamerjackson/crawler/storage/sqlstorage` (see `docs/storage-sqlstorage.md`)
- `proto/crawler`, `proto/greeter` – services: (see `docs/proto.md`)
- `version` – build version info: (see `docs/version.md`)
- `auth` – handler auth wrapper: (see `docs/auth.md`)