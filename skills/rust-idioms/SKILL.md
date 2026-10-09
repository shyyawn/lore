---
name: rust-idioms
description: >-
  Writes, restyles, and reviews Rust using idioms from Rust 1.56 through
  1.99 (edition 2021, let-else, OnceLock, async fn in traits, LazyLock,
  &raw, edition 2024, async closures, let chains, if-let guards,
  assert_matches, cargo fix / clippy --fix) and 2024–2026 architecture
  practices (stdlib-first, src layout, consumer-side traits, Result + ?).
  Use when generating, editing, reviewing, or modernizing Rust; when the
  user mentions idiomatic Rust, 2026 Rust, rust-version, edition 2024,
  clippy, or matching Cargo.toml.
---

# Rust 2026

Write Rust as if `cargo clippy --fix` already ran against the crate's
`rust-version`. Do not emit tutorial Rust (`try!`, `unwrap` in libraries,
`lazy_static` on 1.80+, `async-trait` for static dispatch on 1.75+,
`extern crate`, `mod.rs` next to a 2018+ tree).

Full catalogs: [versions.md](versions.md) (1.56→now),
[modernizers.md](modernizers.md) (`cargo fix` / clippy),
[architecture.md](architecture.md) (2024–2026 structure). Kit:
`git-repo-setup-rust`. Tests: `rust-unit-tests`. Runtime: `rust-tokio`.
HTTP: `rust-axum`. Webview desktop: `rust-tauri`. Native tool UI:
`rust-egui`. GPUI: `rust-gpui`. Widgets: `rust-gpui-kit`. Service
internals: `rust-backend`. Aggregates: `rust-ddd`. More than one
package: `rust-mono-repo`. Collections: `choose-collections`.
Keys: `identity`.

## First step

Read `Cargo.toml` (`edition`, `rust-version`) and
`rust-toolchain.toml` / mise `rust` if present. Target **`rust-version`**
(MSRV). If none, target the toolchain channel. Do not bump either to
unlock an idiom. Do not bump `edition` as a drive-by.

| `rust-version` | Always use | Not yet |
| --- | --- | --- |
| 1.99+ | everything below plus `Vec::into_parts`, edition-2024 workspace `default-features` override | 1.100; `gen { yield }` unless the crate already enables it |
| 1.96 | `assert_matches!`, `core::range` | `Vec::into_parts` |
| 1.95 | `if let` guards on `match` arms | `assert_matches!` |
| 1.88 | let chains on **all** editions; `#[unsafe(naked)]` | 1.95 guards |
| 1.87 | `std::io::pipe`, `Vec::extract_if` | let chains off edition 2024 |
| 1.86 | trait upcasting (`dyn A` → `dyn B` when `A: B`) | |
| 1.85 | edition 2024, `async \|\| {}`, `use<..>` precise capturing | upcasting |
| 1.82 | `&raw const` / `&raw mut`, `#[expect]` if missed at 1.81 | edition 2024 |
| 1.81 | `core::error::Error`, `#[expect(lint)]` | `&raw` |
| 1.80 | `LazyLock` / `LazyCell` | `core::error::Error` |
| 1.75–1.79 | `async fn` in traits (static), RPITIT | `LazyLock` |
| 1.70–1.74 | `OnceLock` / `OnceCell`, Cargo `[lints]` (1.74) | AFIT |
| 1.65–1.69 | `let-else`, GATs | `OnceLock` |
| 1.63–1.64 | `thread::scope`, `rust-version` in Cargo.toml | `let-else` |
| 1.56–1.62 | edition 2021, `{ident}` in formats (1.58), destructuring assign (1.59) | `thread::scope` |

Nightly `#![feature]` APIs are out of scope unless the crate already
enables them. Edition 2024 needs rustc **1.85+**. A 1.84 MSRV stays
edition 2021.

## After every Rust edit

```bash
cargo fmt -- <files>
cargo clippy --fix --allow-dirty -p <package>
cargo test -p <package>
```

Write the modern form the first time. Do not write old Rust and wait
for clippy. Formatter: rustfmt. Do not introduce a second one
(`git-repo-setup-rust`).

## When it breaks

| Symptom | Usually means |
| --- | --- |
| `LazyLock` / `async \|\|` / `assert_matches!` missing | MSRV is below that row. Write to `rust-version`; do not bump |
| `edition = "2024"` fails to parse | toolchain / MSRV below 1.85. Keep edition 2021 |
| let chains fail on edition 2021 | MSRV below 1.88. Nested `if let` or upgrade is not yours to do |
| `error: `gen` is a keyword` | edition 2024 reserved it. Rename; `r#gen` only as a last resort |
| clippy `--fix` wants `OnceLock` and CI is 1.69 | MSRV below 1.70. Keep `once_cell` if already there |
| `async-trait` still required for `dyn Trait` | AFIT is static dispatch. Do not rip a working `#[async_trait]` on a trait object |
| `cargo fix --edition` rewrote drop order | conservative preserve. Prefer 2024 semantics when the crate **is** 2024 |

## Language (1.56 → now)

- Edition in `Cargo.toml`. 2018+ prelude — no `extern crate`. No
  `mod.rs` in new modules (`foo.rs` + `foo/`).
- `let-else` (1.65+) for the happy path. Nested `if let` stays when
  both branches work.
- Let chains (edition 2024, or 1.88+ any edition):
  `if let Some(x) = a && let Some(y) = b`. Not `if (let …)`.
- `match` `if let` guards (1.95+). Below 1.95, a nested `if let` in
  the arm.
- `async fn` in traits (1.75+) for static dispatch. `#[async_trait]`
  only when the crate already uses it, or when you need `dyn`.
- Async closures (1.85+) when the future must borrow captures.
  A sync closure returning `async {}` cannot.
- `OnceLock` (1.70+) / `LazyLock` (1.80+). No new `lazy_static` /
  `once_cell`.
- `&raw const` / `&raw mut` (1.82+). Not `ptr::addr_of!` in new code.
- `#[expect(lint)]` (1.81+) when the lint must fire if the reason
  dies. `#[allow]` only for a standing exception.
- Precise capturing `impl Trait + use<'a>` (1.82+, default-all in
  edition 2024). Do not cargo-cult `+ '_`.
- Format: `{ident}` (1.58+). No `format!("{}", ident)` for a named
  capture.
- No `unwrap` / `expect` in library paths. `?` and typed errors.
  `expect` only when a violated invariant is a bug, with a reason.
- No `clone()` to silence the borrow checker. Restructure, or clone
  at an owned boundary you already named.

## Architecture (2024–2026)

Stdlib-first: do not add a crate the standard library now covers.
Same instinct as Go ([architecture.md](architecture.md)).

| Need | Use | Do not add |
| --- | --- | --- |
| Lazy init | `OnceLock` (1.70+) / `LazyLock` (1.80+) | new `once_cell` / `lazy_static` on those pins |
| Errors (lib) | `thiserror` | `anyhow` inside a library; `failure` |
| Errors (bin) | `anyhow` (or the repo's `eyre` / `color-eyre`) | a second error crate |
| HTTP server | `rust-axum` (`axum` + tokio); honor `actix-web` | Rocket / warp as fashion; a second server |
| HTTP client | `reqwest` (async) / `ureq` if already sync | a second client |
| DB | sqlx; honor Diesel / SeaORM | sqlx next to Diesel |
| Log | `tracing` | `println` in libraries; new `log` + `env_logger` next to tracing |
| CLI | `clap` derive; honor `argh` / `pico-args` | a new CLI crate beside an existing one |
| Desktop (webview) | `rust-tauri` (Tauri 2); honor Dioxus desktop | Electron; Tauri 3 alpha; a second shell |
| Desktop (tool UI) | `rust-egui` (eframe); honor iced / Relm4 / Slint | restyle them to egui |
| Desktop (Zed-like) | `rust-gpui`; widgets `rust-gpui-kit` | GPUI as fashion on a new tool |
| Serialize | `serde` | hand-rolled JSON next to serde |
| Async runtime | `rust-tokio`; honor `async-std` / `smol` | a second runtime |

Layout is earned: start as `src/main.rs` or `src/lib.rs` next to
`Cargo.toml`. Grow `src/<noun>.rs` when a second boundary appears.
No `utils/`, `helpers/`, `common/`, `domain/` / `usecase/` /
`adapter/` unless the repo is already that shape. Kit:
`git-repo-setup-rust`. Do not recopy it.

- Name modules for what they **are**.
- One-way imports: domain must not import axum, clap, sqlx, tauri,
  egui, gpui, or gpui_kit types.
- Traits at the **consumer**, methods that consumer needs. Do not
  export a 20-method trait "for mockall".
- Construct clients in `main` and pass them down. No
  `LazyLock<Client>` you own as hidden control flow.
- `Send` + `Sync` on spawned work. Do not hide `!Send` with
  `spawn_local` (`rust-tokio`).

## Errors, async, I/O

- Wrap at the boundary that knows the context (`#[error("open db: {0}")]`).
  Messages are lowercase, no trailing punctuation.
- `thiserror` enums in libraries. `anyhow::Context` in binaries.
  Match the crate.
- Never `unwrap` a `Result` in a library. Never compare
  `err.to_string()`.
- Tasks have a lifetime the caller can see: `JoinHandle`, `JoinSet`,
  or shutdown. No fire-and-forget `tokio::spawn` in a library.
- Structured `select!`, mutex-across-await: `rust-tokio`.
- Timeouts on I/O. `tokio::time::timeout` or client builder
  timeouts. No unbounded `reqwest::get`.
- Router / extractors / `serve`: `rust-axum`.

## Tests

How to write them: `rust-unit-tests`. Kit runner:
`git-repo-setup-rust`.

## LLM traps — never generate these

- `unwrap` / `expect("...")` in library code; `panic!` for a user error
- `lazy_static` / `once_cell` on a 1.70+ / 1.80+ MSRV
- `#[async_trait]` for static dispatch on 1.75+
- `extern crate`; `mod.rs` in a new 2018+ module
- `clone()` as the borrow-checker escape; `Rc<RefCell<_>>` as default
  shared state
- `Box<dyn Error>` in a library that already has `thiserror`
- `unsafe` without a `// SAFETY:` next to the block
- `#[allow(dead_code)]` / `#[allow(clippy::all)]`
- A new `utils` / `helpers` / `common` module
- Nightly `gen` blocks, `feature(...)`, or edition 2024 on an MSRV
  below 1.85

## Do not

- Restyle unrelated files, or rewrite comments that already tell the truth.
- Extract a helper until the third copy.
- Add generics, trait objects, or `async` only to look modern.
- Bump `rust-version` or `edition` to unlock a line.
- Replace axum / actix / Diesel / clap / Tauri / egui / GPUI as a
  drive-by restyle.
- Recopy `git-repo-setup-rust`, `rust-tokio`, `rust-axum`,
  `rust-tauri`, `rust-egui`, `rust-gpui`, `rust-gpui-kit`, or
  `rust-backend` catalogs here.
