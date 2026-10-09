# Architecture and practices (2024–2026)

Trends that settled in real crates (tokio, axum, sqlx, tracing, clap,
the stdlib `OnceLock` / `LazyLock` / AFIT line) — not hexagonal folder
fashion.

## Stdlib-first

The stdlib closed the gaps that used to justify a starter kit of deps:

- 1.56 edition 2021 → disjoint capture, array `IntoIterator`
- 1.63 `thread::scope` / `rust-version`
- 1.65 `let-else` / GATs
- 1.70 `OnceLock`
- 1.75 `async fn` in traits
- 1.80 `LazyLock`
- 1.82 `&raw` / `use<>`
- 1.85 edition 2024 / async closures
- 1.96 `assert_matches!`

Add a crate when it does something the standard library will not (a
database driver, serde, tokio, axum, thiserror). Do not add a second
library for lazy init, format, or iterators.

axum / actix / clap / Diesel / Tauri / egui / GPUI stay if the
project already has them. Do not replace them as a drive-by
restyle. Do not introduce axum or Tauri for a 40-line CLI.
Runtime: `rust-tokio`. HTTP: `rust-axum`. Webview desktop:
`rust-tauri`. Native tool UI: `rust-egui`. GPUI: `rust-gpui`.
Widgets: `rust-gpui-kit`.
Service internals: `rust-backend`. Layout of many crates:
`rust-mono-repo`.

## Layout

Official instinct: start as one package next to `Cargo.toml`.
`cargo new` is `src/main.rs`. `cargo new --lib` is `src/lib.rs`. A
binary that needs tests of logic grows `src/lib.rs`; `main.rs` stays
wiring.

```
src/main.rs            # wiring only: clap, tracing, tokio::main, exit
src/lib.rs             # when tests or a library exist
src/<noun>.rs          # named for the noun
Cargo.toml             # edition, rust-version
```

- Tests live next to the code (`foo.rs` + tests module) or under
  `tests/` for the public API. How: `rust-unit-tests`.
- `main.rs` stays small: construct deps, run, exit. Business logic is
  not in `main` once it has tests.
- `mod.rs` is not the 2018+ default. `foo.rs` + `foo/bar.rs`.

Do **not** create `domain/`, `usecase/`, `adapter/`, `controller/`,
`repository/`, `utils/`, `helpers/`, `common/` layers for a small
crate. Flatten. Extract a module when an import cycle or a second
binary forces it.

Dual-store / cache: `source-of-truth`. Schema types: `data-modeling`.
Vec vs HashMap: `choose-collections`. Keys: `identity`.

Inside a service (handlers, persistence, shutdown): `rust-backend`.
When invariants appear: `rust-ddd` — still inside the crate, still no
those folders. More than one `Cargo.toml`: `rust-mono-repo`. Default
stays **this** tree (one package).

## Dependency direction

One-way:

```
main → http or cli → <domain>
<domain> → std / vendor SDK only
```

Domain modules must compile without axum, clap, sqlx, tauri, egui,
gpui, or gpui_kit types. Config that is just "how we dial" belongs
next to the client, not under the CLI.

## Components

- **Traits at the consumer.** The caller declares the two or three
  methods it calls. The producer does not export a 20-method trait
  "for mockall".
- **Fakes over mocks.** An in-memory fake in the test module beats
  `mockall` for most domain tests. `mockall` is fine at a stubborn I/O
  boundary, not on every struct.
- **No global clients.** Pools, HTTP clients, and tracers are
  constructed in `main` and passed down. `LazyLock` is for a process
  singleton that cannot take an argument, not for a DB pool.
- **Options:** a struct of options for 2+ optional fields. Builder
  only when you are writing a public crate that must stay compatible.
  Do not add `with_x()` on an internal module with one caller.
- **Config:** typed struct, filled from clap/env in `main`. No
  `config` crate for a handful of flags. No module named `config`
  that accumulates unrelated fields.

## Concurrency

- Every task's lifetime is visible: a `JoinHandle`, a `JoinSet`, or a
  server graceful shutdown. Named Tokio forms: `rust-tokio`.
- Honor cancel in loops. `select!` cancel-safety: `rust-tokio`.
- Shared state: mutex or channel ownership, not both on the same data.
- `OnceLock` / `LazyLock` for one-time init. `AtomicU64` /
  `AtomicPtr<T>` for simple counters and snapshots.
- `Send` on work you spawn. Do not hide `!Send` with `spawn_local`.
  `spawn_local` on a `LocalSet` you already run: `rust-tokio`.

## HTTP services (when you add one)

```rust
// TcpListener::bind; axum::serve the router (rust-axum).
// with_graceful_shutdown on SIGINT and SIGTERM
// (rust-tokio shutdown_signal).
```

`GET /livez` (no I/O) and `GET /readyz` (dependency ping). Full
recipes: `rust-backend` `internals.md`. Pin, `Router`, extractors:
`rust-axum`. Runtime: `rust-tokio`.

Identity stays an argument. Do not fish it out of an extension the
domain has to know about.

## Desktop (when you add one)

Webview (Svelte / other web UI in a native shell): `rust-tauri`.
Tree: `rust-tauri-app-structure`. Native tool UI: `rust-egui`.
Zed-like retained UI: `rust-gpui` (default is **no** on a new
tool). Widgets: `rust-gpui-kit`. Honor iced / Relm4 / Slint /
Dioxus desktop if already there. Do not restyle them.

## Logging

- Binary: `tracing_subscriber` once in `main` (fmt for CLI, JSON for
  services).
- Library/domain: `tracing::instrument` / `tracing::error!`. Do not
  install a subscriber in a library.
- `span` per operation. Errors: `tracing::error!(?err, "listen")` —
  do not `err.to_string()` into the message.

## Tooling

```toml
[package]
edition = "2024"
rust-version = "1.99"

[lints.rust]
unsafe_op_in_unsafe_fn = "deny"

[lints.clippy]
correctness = "deny"
```

Gate: rustfmt, clippy, `cargo test`. Vuln: `cargo audit` or
`cargo deny` when the crate already has it (`git-repo-setup-rust`).
No `curl | sh` in the Justfile.

CI that serious 2025–2026 crates run: `cargo fmt --check`,
`cargo clippy --all-targets`, `cargo test`, audit when tooled.

## What 2024–2026 code stopped reaching for

| Stopped | Instead |
| --- | --- |
| `lazy_static` / `once_cell` on 1.80+ | `OnceLock` / `LazyLock` |
| `#[async_trait]` for static dispatch | `async fn` in the trait (1.75+) |
| `failure` / `Box<dyn Error>` in new libs | `thiserror` |
| `println!` in libraries | `tracing` |
| `mod.rs` in new modules | `foo.rs` + `foo/` |
| `unwrap` as control flow | `?` + typed errors |
| `Rc<RefCell<_>>` as default sharing | ownership, or `Arc<Mutex<_>>` when shared and `Send` |
| util/common/helpers modules | a noun module or a function in the caller |
| traits defined "for the whole domain" up front | trait at the call site |
| hexagonal `domain/adapter` on a small crate | one crate until cycles force a split |
