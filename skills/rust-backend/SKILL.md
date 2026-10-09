---
name: rust-backend
description: >-
  Writes, restyles, and reviews Rust service internals (thin handlers,
  consumer-side persistence, sqlx default, honor Diesel, config and
  clients constructed at the edge, visible shutdown). Use when
  generating or reviewing Rust backends, repositories, sqlx, Diesel,
  probes, or growing a flat crate. Overlay on rust-idioms. HTTP:
  rust-axum. Runtime: rust-tokio. Rich domain: rust-ddd.
---

# Rust backend 2026

Inside a service. Language, stdlib-first, flatten layout: `rust-idioms`.
Don't-do-this: `rust-100-mistakes-avoid`. Tests: `rust-unit-tests`.
Runtime: `rust-tokio`. HTTP: `rust-axum`. Process layout:
`rust-idioms` `architecture.md`. Aggregates: `rust-ddd`. Recipes:
[internals.md](internals.md).

Sources: sqlx, axum examples for the thin-handler idea. Not hexagonal
trees. Not a Router dump (`rust-axum`).

## First step

1. Read `Cargo.toml`. Target `rust-version` / `edition`. Do not bump.
2. `axum` in the crate: HTTP is `rust-axum`. `tokio`: runtime is
   `rust-tokio`. Honor `actix-web` / `warp` / Rocket — do not restyle.
   New service with none: **axum** + **tokio** (`rust-axum`).
3. Match the module that is already there. Do not invent `domain/` /
   `usecase/` / `adapter/` / `controller/` / `repository/` trees.

## After every edit

```bash
cargo fmt -- <files>
cargo clippy -p <package>
cargo test -p <package>
```

## What this skill owns

| Own | Leave |
| --- | --- |
| Thin handler: extract, one call, map errors | `Router`, extractors, `serve` — `rust-axum` |
| Persistence trait at the **consumer**, 2–3 methods | SQL dialect, migrations flavor |
| Clients and config constructed at the edge, passed down | `LazyLock` for a true process singleton |
| Probe policy; drain then close the pool | Signal + `JoinSet` — `rust-tokio`; `with_graceful_shutdown` — `rust-axum` |
| Growing a flat crate when a cycle or a second binary appears | Workspace split — `rust-mono-repo` |

## Inside a service

Keep the HTTP file boring. Put rules in functions or types next to it,
in the **same crate**, until an import cycle or a second binary forces
a split.

```
src/main.rs          # tokio, tracing, clap, serve, shutdown
src/lib.rs           # optional; tests of logic
src/item.rs          # types + rules
src/store.rs         # SQL / client that implements the consumer trait
src/http.rs          # axum router + handlers
```

Handler: extract → call one function → map errors to status. No
business rules in the handler. No `unwrap` on user input. Recipes:
[internals.md](internals.md). 4xx vs 5xx: `api-contracts`. Actor /
tenant: `authz-boundaries`.

## Persistence

Schema types: `data-modeling`. Keys: `identity`. Expand/contract:
`evolve-safely`. Tenant in the query: `authz-boundaries`. Recipes:
[internals.md](internals.md).

| Job | Default | Honor instead when |
| --- | --- | --- |
| Postgres / MySQL / SQLite | sqlx | handful of queries → sqlx still, without `query!` if the crate already uses `query()` |
| Diesel | **no** | `diesel` already in `Cargo.toml` |
| SeaORM / sea-query | **no** | already there |
| Auto-migrate / schema push | **no** on a live DB | empty greenfield (`evolve-safely`) |

The module that **calls** storage declares the trait with the methods
it needs. The SQL type is concrete and lives beside it. Name it
`Store`, not `Repository`, unless the repo already says repository.

- Return `Item`, not `Option<Item>`, unless missing is the success
  path. `Error::NotFound` otherwise.
- Fake in the test module. Do not generate a 15-method mock of a type
  you own.
- One pool for the process. Open once. Ping before serving. Not per
  request.
- sqlx: map rows to package types in the store. Do not return
  `PgRow` from an API. Do not inject `PgPool` into domain functions.
  `query!` / `query_as!` when the crate already compiles queries;
  `query_as` when it does not.
- CRUD with no rules may call sqlx from the handler. Add the consumer
  trait when a test seam or a rule appears.
- Diesel (honor only): `diesel::Connection` / pool the crate uses.
  Filters include tenant. Do not restyle a working Diesel store to
  sqlx as a drive-by.

## Config and clients

Construct in `main`. Pass down. No package-level mutable clients you
own.

- Typed config struct. clap/env at the edge. No `config` crate for a
  handful of fields. No module named `config` that accumulates
  unrelated keys.
- HTTP client: explicit timeout, not a default `reqwest::Client` with
  none.
- Options struct for 2+ optional fields. No `with_x` on an internal
  module.
- Logs: `tracing` with request `Span`. JSON subscriber in `main` for
  services.
- OpenTelemetry: wrap the router **only if** the crate already has
  `opentelemetry` / `tracing-opentelemetry`. Do not add OTel to a
  greenfield service. Exclude `/livez` and `/readyz` from spans.

## Shutdown

Signal and `JoinSet`: `rust-tokio`. `axum::serve` graceful:
`rust-axum`. This skill owns **drain then close the pool**. Shutdown
timeout uses a fresh token, not the already-cancelled signal. Recipe:
[internals.md](internals.md).

Probes: `GET /livez` (no I/O — process up) and `GET /readyz` (`acquire`
or `SELECT 1` the pool). Do not ping the DB on liveness.

## Growth

Start one crate. Split when:

| Pressure | Split |
| --- | --- |
| Import cycle | Extract the noun that both sides need |
| Second binary | `src/bin/<name>.rs` or workspace (`rust-mono-repo`) |
| Handler file is a thousand lines of rules | Types + functions in the same crate first |

Do not split so two crates share tables. Do not restyle a working flat
service into layers as a drive-by.

## When the domain got rich

Load `rust-ddd` only if an invariant must hold across fields, or
another module must react without importing you. CRUD with validation
is still this skill.

## Review workflow

```
Rust backend:
- [ ] Handler is extract → one call → map errors
- [ ] Trait at the consumer, 2–3 methods; fake in tests
- [ ] Error::NotFound (etc.); no unwrap; no err.to_string() map
- [ ] sqlx rows mapped at the store; Diesel honored if already there; Ping before serve
- [ ] Clients constructed in main, passed down
- [ ] No domain/ usecase/ adapter/ trees; no util module
- [ ] SIGINT+SIGTERM; timeouts; graceful shutdown then close pool
- [ ] /livez (no I/O) + /readyz (Ping)
```

## LLM traps — never generate these

- `domain/` / `usecase/` / `adapter/` / `controller/` / `repository/` folders
- Producer-side `trait Repository { … }` in the store module
- `with_x` builders, a `config` module of unrelated fields
- Default `reqwest` / sqlx with no timeout, no shutdown
- `signal::ctrl_c()` only (misses Kubernetes `SIGTERM`)
- `LazyLock<PgPool>` you construct as hidden control flow
- Returning `PgRow` / injecting `PgPool` into domain code
- Ping on `/livez` (that is `/readyz`; a slow DB restarts the pod)
- Adding actix / Rocket / Diesel / SeaORM / OTel on a greenfield axum+sqlx service
- Restyling working Diesel to sqlx (or sqlx to Diesel) as a drive-by
- `unwrap` in handlers; `println` instead of `tracing`

## Do not

- Duplicate `rust-idioms`, `rust-tokio`, or `rust-axum` catalogs here.
- Restyle unrelated files in the name of a backend pass.
- Load `rust-ddd` for a CRUD handler.
