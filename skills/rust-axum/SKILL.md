---
name: rust-axum
description: >-
  Overlay on rust-idioms and rust-tokio: pin axum, Router, extractors,
  State, IntoResponse, middleware, axum::serve plus graceful shutdown.
  Use when generating, editing, or reviewing axum; when the user
  mentions axum, Router, extract, State, Path, with_state, or
  with_graceful_shutdown.
---

# Axum 2026

Follow `rust-idioms` and `rust-tokio`. This file fills the **axum**
pin, Router, extractors, and `serve`. Do not add axum to a 40-line
CLI. Do not invent an `axum-app-structure` tree — layout stays
`rust-backend` / `rust-idioms`.

Sources: official axum docs (`docs.rs/axum`). Not a tower-http dump.
Not actix-web versus axum wars. Persistence: `rust-backend`. Runtime:
`rust-tokio`. 4xx: `api-contracts`. Tests: `rust-unit-tests`.

## First step

1. Read `Cargo.toml`. Pin is `axum`. Do not bump it. Do not pin
   `hyper` / `tower` yourself next to it unless the crate already
   does.
2. Honor the HTTP crate already there (`axum`, `actix-web`, `warp`,
   Rocket). Do not restyle actix-web to axum as a drive-by.
3. No HTTP server and the task is not an HTTP service: **stop**.
   `rust-idioms`. New HTTP service with none: **axum** on Tokio.

`actix-web` / `warp` / Rocket: this file does not apply. Thin handler
policy still `rust-backend`.

## Pin

| Pin | Always use | Not yet |
| --- | --- | --- |
| 0.8 | `/{id}`, catch-all `/{*rest}`, `axum::serve(listener, app)`, `Option<E>` extractors | 0.9 |
| 0.7 | `axum::serve(listener, app)`; catch-all `/*rest` | 0.8 `/{*rest}` |
| 0.6 | `hyper::Server` + `Router::into_make_service` | `axum::serve` |

Axum 0.8 MSRV is **1.80**. A crate `rust-version` below that stays
on 0.7. Do not bump `rust-version` or `axum` to unlock a path syntax.

Write the modern form for **that** pin. Do not emit 0.6 `Server::bind`
on a 0.7+ crate.

## After every axum edit

```bash
cargo fmt -- <files>
cargo clippy -p <package>
cargo test -p <package>
```

Handler tests: `rust-unit-tests` `domains.md` (`oneshot` /
`ServiceExt`). Honor `axum-test` if already there.

## When it breaks

| Symptom | Usually means |
| --- | --- |
| 404 on a nested wildcard | 0.8 wants `/{*rest}`, not `/*rest` |
| `serve` missing | 0.6 pin. `hyper::Server` |
| Extractor skipped in a test | called the handler fn; Router never ran |
| State not `Clone` | wrap in `Arc` or use `FromRef` |
| Body too large / hung POST | no `DefaultBodyLimit`; unbounded read |
| actix-web + axum in one crate unasked | did not stop |

## What this skill owns

| Own | Leave |
| --- | --- |
| Pin, `Router`, extractors, `State` / `FromRef`, `IntoResponse`, middleware, `serve` + graceful | `rust-idioms` spelling; Tokio tasks (`rust-tokio`) |
| | Thin handler vs store, sqlx, probes (`rust-backend`) |
| | Layout tree (`rust-idioms` `architecture.md`) |
| | Status mapping policy (`api-contracts`) |

## Hard rules

- Handler: extract → **one** call → `IntoResponse`. No business rules
  in the handler. No `unwrap` on user input. Sentinels → status at
  this boundary (`api-contracts`).
- `State` is `Clone` (usually `Arc<…>`). Nested state: `FromRef`.
  Do not `Extension` for process deps you can put on `State`.
- Identity is an extractor or an argument. Do not make the domain
  fish `Extension<User>` out of a request.
- Parse at the edge: `Json<T>`, `Query<T>`, `Path<T>`. Rejection is a
  4xx. Never `serde_json::from_slice` an unbounded body.
- `DefaultBodyLimit`. Do not `read_to_end` unbounded.
- Serve with `axum::serve` (0.7+) on a `tokio::net::TcpListener`.
  Graceful: `with_graceful_shutdown` + `rust-tokio` `shutdown_signal`.
  Drain HTTP, then close the pool (`rust-backend`).
- Middleware is `from_fn` / `Layer`. Honor `tower-http`
  (`TraceLayer`, CORS) if already there. Do not add CORS as fashion.
- `/livez` and `/readyz` stay `rust-backend`. Exclude them from
  spans when OTel is already in the crate.

## Default shapes

0.8 paths. 0.7: same `{id}`; catch-all is `/*rest`.

```rust
let app = Router::new()
    .route("/items/{id}", get(get_item))
    .route("/livez", get(livez))
    .with_state(state);

axum::serve(listener, app)
    .with_graceful_shutdown(shutdown_signal())
    .await?;
```

Handler body (extract → one call → `IntoResponse`): `rust-backend`
`internals.md`. `shutdown_signal`: `rust-tokio`.

Routers: `nest` / `merge` when a second prefix appears. Keep each
router thin. sqlx stays `rust-backend`.

## Do not add

| Need | Use | Do not add |
| --- | --- | --- |
| HTTP | axum already there | actix-web / Rocket / warp beside it |
| New small server | this pin | a second framework |
| Runtime | `rust-tokio` | `async-std` under axum |
| Extra extractors | honor `axum-extra` | add it as fashion |
| Hyper / tower pin | let axum pick them | `hyper==` next to `axum` unasked |

## LLM traps — never generate these

- `/*rest` catch-all on an 0.8 pin (`/{*rest}`)
- `hyper::Server::bind` on 0.7+
- Calling a `Path` handler as a bare fn in tests (Router never ran)
- `Extension` for `PgPool` / a store you can put on `State`
- `unwrap` in handlers; `println` instead of `tracing`
- Adding axum next to actix-web / Rocket
- `features` dump (`ws`, `multipart`, `headers`) on a crate that
  does not use them
- Inventing `src/routes/` / `handlers/` / `controllers/` hexagonal
  trees
- Bumping axum 0.7 → 0.8 to unlock `/{*rest}`

## Do not

- Restyle a working actix-web / warp / Rocket app into axum as a
  drive-by.
- Invent a `rust-axum-app-structure` tree. Honor
  `rust-backend` / `rust-idioms`.
- Recopy `rust-tokio` spawn / mutex catalogs here.
- Recopy `rust-backend` sqlx recipes here.
- Teach a tower-http encyclopedia.
