# Go SQL query builders and SQLite drivers (as of 2026-12-02)

Research for [#21](https://github.com/devinsba/mcp-gateway/issues/21), feeding the open question
[Which Go SQL query builder (#3)](https://github.com/devinsba/mcp-gateway/issues/3).
Context: storage sits behind a repository interface, SQLite by default, PostgreSQL plausible later
(ADR 0011), and the Gateway ships as a static binary for macOS, Windows and Linux (ADR 0001).

This file records facts only. It does not choose.

## Method and sources

- **Releases and latest commits** come from the Go module proxy, which records each tag's commit
  time and resolves the default branch to its newest commit:
  `https://proxy.golang.org/<module>/@latest`, `/@v/list`, `/@v/<ver>.info`, `/@v/<branch>.info`.
- **Features** come from each module's own source and docs, read from the module zip at the latest
  release (`https://proxy.golang.org/<module>/@v/<ver>.zip`), plus pkg.go.dev.
- **Archived status** comes from the GitHub repo pages. The GitHub REST API was not reachable for
  repos outside this one in this session.
- **Not verified:** `atlasgo.io` was unreachable from this session, so Atlas licensing and its
  Community Edition terms are not covered here.

## Query builders

| | sqlc | Squirrel | goqu | Jet | Bob |
|---|---|---|---|---|---|
| Module | `github.com/sqlc-dev/sqlc` | `github.com/Masterminds/squirrel` | `github.com/doug-martin/goqu/v9` | `github.com/go-jet/jet/v2` | `github.com/stephenafamo/bob` |
| Latest release | v1.31.1, 2026-04-22 | v1.5.4, 2023-03-17 | v9.27.0, 2026-11-18 | v2.16.1, 2026-10-06 | v0.51.0, 2026-11-22 |
| Newest default-branch commit | 2026-12-01 | 2024-02-27 | 2026-11-19 | 2026-11-07 | 2026-11-22 (the v0.51.0 tag) |
| Archived | No | No, but README says "complete", maintenance only | No | No | No |
| Style | Codegen from hand-written SQL | Fluent builder, no codegen | Fluent builder, no codegen (optional struct scanning) | Codegen from a live DB schema, then type-safe builder | Builder, plus optional ORM codegen and sqlc-like query codegen |
| SQLite | Yes, Go output marked **Beta** (MySQL/PostgreSQL **Stable**) | Yes (placeholder `Question`) | Yes, `dialect/sqlite3` | Yes, `sqlite` package | Yes, full support in all layers |
| Multi-dialect | Per-engine; you write SQL per dialect | One builder, placeholder format per DB (`Question`, `Dollar`, `Colon`, `AtP`) | Built for it: mysql, postgres, sqlite3, sqlserver | postgres, mysql, sqlite (CockroachDB, MariaDB tested) | psql, mysql, sqlite, each dialect hand-written and separate |
| Migrations built in | No; parses migration dirs of atlas, dbmate, golang-migrate, goose, sql-migrate, tern | No | No | No | No runtime migrator; `bobgen-sql` applies migration files to a throwaway DB only to generate code |
| Version stability | v1 | v1 | v9 | v2 | v0 (pre-1.0) |

### Notes per builder

**sqlc.** Language support table:
[docs/reference/language-support.rst](https://github.com/sqlc-dev/sqlc/blob/v1.31.1/docs/reference/language-support.rst)
lists Go SQLite as Beta. Generated code for SQLite uses `database/sql` (`sql_package` defaults to
`database/sql`; config reference). Migrations:
[docs/howto/ddl.md](https://github.com/sqlc-dev/sqlc/blob/v1.31.1/docs/howto/ddl.md) says
"sqlc does not perform database migrations for you" and lists the tools whose files it parses.
The sqlc tool itself embeds `github.com/ncruces/go-sqlite3` (go.mod); v1.31.1's changelog
"Downgrade github.com/ncruces/go-sqlite3 to v0.32.0". That only affects the sqlc binary, not
the Gateway's runtime driver. Release cadence: v1.29.0, v1.30.0, v1.31.0 (2026-04-19), v1.31.1.

**Squirrel.** README banner: "Squirrel is 'complete'. Bug fixes will still be merged (slowly).
Bug reports are welcome, but I will not necessarily respond to them." Last release 2023-03-17,
last commit 2024-02-27. GitHub page: 8.0k stars, 69 open issues, 34 open PRs.
Source: [README](https://github.com/Masterminds/squirrel),
[placeholder.go](https://github.com/Masterminds/squirrel/blob/master/placeholder.go).

**goqu.** Releases stalled at v9.19.0 (2023-11-21), then resumed: v9.20.0 through v9.27.0 were all
tagged 2026-11-03 to 2026-11-18, with features and security fixes (v9.24.0 fixed SQL injection in
the `sqlserver` interpolation and identifier quoting). See
[HISTORY.md](https://github.com/doug-martin/goqu/blob/master/HISTORY.md). Takes any
`database/sql`-shaped `SQLDatabase` interface (`database.go`). Its tests use `mattn/go-sqlite3`
(go.mod). Minimum Go 1.26.

**Jet.** README: "**ANY** SQL driver that implements Go's standard `database/sql` interface can be
used" at runtime. The `jet` generator reads the schema from a live database and by default uses
`github.com/mattn/go-sqlite3` for SQLite (CGO), "can be replaced, if needed". No migration tool.
Source: [README](https://github.com/go-jet/jet). Release cadence about every 2 to 5 months
(v2.14.0 2025-10-18, v2.14.1 2026-01-22, v2.15.0 2026-05-21, v2.16.0 2026-08-31, v2.16.1 2026-10-06).

**Bob.** README support table: Postgres, MySQL/MariaDB and SQLite all have queries, models, ORM
gen, factory gen and query gen. Dialect packages `dialect/psql`, `dialect/mysql`, `dialect/sqlite`.
`bobgen-sqlite` reads a live DB and supports drivers `modernc.org/sqlite` (default),
`github.com/mattn/go-sqlite3`, `github.com/ncruces/go-sqlite3` and libSQL. `bobgen-sql` takes a
glob of migration files and applies them in order to a temporary database to generate code
(`gen/bobgen-helpers/helpers.go`, `Migrate`); it is not a runtime migrator. Still v0, so
breaking changes between minors are possible. Releases roughly monthly
(v0.46.0 2026-06-11 to v0.51.0 2026-11-22). Source: [README](https://github.com/stephenafamo/bob).

## Migration tools

| | goose | golang-migrate | Atlas |
|---|---|---|---|
| Module | `github.com/pressly/goose/v3` | `github.com/golang-migrate/migrate/v4` | `ariga.io/atlas` |
| Latest release | v3.30.2, 2026-11-25 | v4.20.1, 2026-09-09 | v1.4.0, 2026-11-17 |
| Newest commit | 2026-11-30 | 2026-11-16 | n/a |
| SQLite | `sqlite3` dialect; CLI built on `modernc.org/sqlite` (go.mod) | Two drivers: `database/sqlite` (`modernc.org/sqlite`, pure Go) and `database/sqlite3` (`mattn/go-sqlite3`, CGO); also `sqlcipher` | Not verified (site unreachable) |
| Library use | Takes a `*sql.DB`; embedded migrations via `embed.FS` (`goose.SetBaseFS`) | `WithInstance(*sql.DB, ...)` | n/a |
| Parsed by sqlc | Yes | Yes | Yes |

Because goose and golang-migrate's `WithInstance` accept a `*sql.DB`, they run with whichever
driver opened it, including `ncruces/go-sqlite3`.

## SQLite drivers

| | mattn/go-sqlite3 | modernc.org/sqlite | ncruces/go-sqlite3 |
|---|---|---|---|
| How | CGO binding to the C amalgamation | C SQLite transpiled to Go (ccgo) | SQLite built to Wasm, translated to Go by wasm2go |
| CGO | Required: "you are required to set ... `CGO_ENABLED=1` and have a `gcc` compiler" | None | None ("Go and `x/sys` are the only required dependencies") |
| Latest release | v1.14.53, 2026-11-05 | v1.64.0, 2026-12-01 | v0.38.2, 2026-11-30 |
| Newest commit | 2026-11-17 | 2026-12-01 | 2026-11-30 |
| Bundled SQLite | 3.54.1 | 3.54.1 | 3.54.1 (wasm module v6.7.35401) |
| `database/sql` name | `sqlite3` | `sqlite` | `sqlite3` |
| Version stability | v1 | v1 (with many retracted versions in go.mod) | v0 (pre-1.0) |
| Canonical repo | GitHub | GitLab `cznic/sqlite` (GitHub is a mirror) | GitHub |

### Cross-compilation for macOS, Windows, Linux

- **mattn.** Needs a C cross-compiler per target. README "Cross Compile": "In some cases you are
  required to the `CC` environment variable with the cross compiler", suggests `xgo` from macOS,
  and a musl toolchain with `-ldflags "-linkmode external -extldflags -static"` for a static Linux
  binary. Windows builds need a gcc toolchain such as TDM-GCC.
- **modernc.** Plain `GOOS`/`GOARCH` with `CGO_ENABLED=0`. Supported targets per pkg.go.dev
  include darwin/amd64, darwin/arm64, linux (386, amd64, arm, arm64, loong64, ppc64le, riscv64,
  s390x), windows/amd64, windows/arm64; windows/386 is deprecated until 2027-01-12. Ships one
  generated Go file per GOOS/GOARCH, so an unlisted target does not build. Caveat from the docs:
  "you should use in your go.mod file the exact same version of modernc.org/libc as seen in the
  go.mod file of this repository."
- **ncruces.** Plain `GOOS`/`GOARCH` with `CGO_ENABLED=0`. README: every commit tested on Linux
  (amd64, arm64, 386, arm, riscv64, loong64, ppc64le, s390x), macOS (arm64, amd64), Windows
  (amd64, arm64), several BSDs, illumos, Solaris, Plan 9, and wasm; some OS/CPU combinations have
  limits listed in its support matrix wiki.

### Maturity and history

- **mattn**: the long-standing CGO driver, still in v1.14.x; GitHub page shows 9.3k stars,
  95 open issues, 55 open PRs, not archived.
- **modernc**: v1 with frequent releases; go.mod retracts several versions that broke clients
  (v1.16.0 to v1.17.2, v1.19.0, v1.20.1, v1.29.4, v1.33.0, v1.34.3, v1.42.0).
- **ncruces**: pre-1.0. Changed its engine in 2026: up to v0.32.0 (2026-03-13) it ran the Wasm
  build on the `tetratelabs/wazero` runtime; from v0.33.0 (2026-03-21) it depends on
  `ncruces/go-sqlite3-wasm`, which is generated with `wasm2go` (go.mod of each version).
  README caveats: it replaces SQLite's OS layer with a pure Go VFS, and "memory usage will be higher
  than alternatives" because each connection runs in a Wasm sandbox.

### Performance

Two sources, one a third-party benchmark and one a driver's own docs, so treat both as indicative:

- **[cvilsmeier/go-sqlite-bench](https://github.com/cvilsmeier/go-sqlite-bench)**, run 2026-03-23
  (go1.26.0, Debian 12, amd64). Driver dates there (mattn 2026-03-16, modernc 2026-03-17,
  ncruces 2026-03-21) mean ncruces was v0.33.0, its first wasm2go release. Times in ms, lower is
  better:

  | Benchmark | mattn | modernc | ncruces |
  |---|---|---|---|
  | Simple insert / query | 1480 / 871 | 2419 / 758 | 2719 / 850 |
  | Complex insert / query | 812 / 998 | 1554 / 1068 | 1749 / 1263 |
  | Many N=1000 | 819 | 692 | 837 |
  | Large N=200000 | 376 | 1094 | 528 |
  | Concurrent N=8 | 2395 | 2061 | 2355 |

  Its conclusion: "We cannot declare a clear winner, it all depends on the use case." and
  "SQLite without CGO is possible nowadays."
- **modernc's own docs** (pkg.go.dev): CPU-bound work is slower than native C, with CPU-time ratios
  of 2.0x (unindexed `ORDER BY ... LIMIT 100`), 1.9x (`GROUP BY` aggregate) and 1.3x (correlated
  subquery) against SQLite 3.53.4. It recommends `SetMaxOpenConns` since `database/sql` opens
  connections without limit by default.

## Which builders work with which drivers

All five builders execute through `database/sql`, so at runtime each works with any of the three
drivers. Differences are in their tooling and defaults:

| Builder | Runtime | Tooling / defaults |
|---|---|---|
| sqlc | Generated code uses `database/sql`; any driver | Codegen parses SQL files, needs no DB driver. SQLite tutorial imports `modernc.org/sqlite`. |
| Squirrel | Any `database/sql` driver; use `Question` placeholders | None |
| goqu | Any driver behind its `SQLDatabase` interface | Its own tests use mattn |
| Jet | Any `database/sql` driver | Generator defaults to mattn (CGO) to read SQLite schemas; replaceable |
| Bob | Any `database/sql` driver | `bobgen-sqlite` supports modernc (default), mattn, ncruces, libSQL |

Driver-name note: mattn and ncruces both register `sqlite3`, modernc registers `sqlite`; one binary
cannot import both mattn and ncruces drivers under their default names.
