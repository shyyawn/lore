---
name: rust-tokio
description: >-
  Overlay on rust-idioms: pin Tokio, runtime flavor, spawn vs JoinSet,
  select cancel-safety, time/fs/signal, std Mutex across await. Use when
  generating, editing, or reviewing Tokio; when the user mentions tokio,
  #[tokio::main], spawn, JoinSet, select!, spawn_blocking, or
  CancellationToken.
---

# Tokio 2026

Follow `rust-idioms`. This file fills the **Tokio** pin, runtime, and
task lifetime. Do not add Tokio to a 40-line sync CLI.

Sources: official Tokio docs (`tokio.rs`, docs.rs `tokio`). Not a
tutorial dump. HTTP on this runtime: `rust-axum`. Persistence:
`rust-backend`. Tests: `rust-unit-tests`.

## First step

1. Read `Cargo.toml`. Pin is `tokio` (version + features). Do not
   bump it. Do not add `features = ["full"]` to a library.
2. Honor `async-std` / `smol` if that is already the runtime. Do not
   restyle them to Tokio as a drive-by.
3. `axum` in the same crate: still this file for tasks and IO.
   Router / extractors: `rust-axum`.

No async runtime and the work is sync: **stop**. `rust-idioms`.

## Pin

| Pin | Always use | Not yet |
| --- | --- | --- |
| 1.53+ (current LTS) | `JoinSet`, `timeout`, `try_join`, unix `signal` | Tokio 2 |
| 1.51 LTS | 1.51 APIs | bumping to 1.53 to unlock a line |
| 1.47–1.50 | that minor | 1.51-only APIs |
| 1.x below 1.47 | that minor | bumping to unlock a later API |

Tokio MSRV is **1.71** on 1.48+. A crate `rust-version` below that
cannot take a newer Tokio. Do not bump `rust-version` to unlock
Tokio.

Write the modern form for **that** pin. `#[tokio::main]` / `#[tokio::test]`
need the `macros` feature.

## After every Tokio edit

```bash
cargo fmt -- <files>
cargo clippy -p <package>
cargo test -p <package>
```

Honor `#[tokio::test]` when the crate already depends on Tokio.
Do not add Tokio as a test-only runtime beside `async-std`.

## When it breaks

| Symptom | Usually means |
| --- | --- |
| Deadlock / runtime stall | `std::Mutex` held across `.await`, or `std::fs` / `std::thread::sleep` on the runtime |
| `spawn` panics `!Send` | Future captured `Rc` / `&`. `Arc`, or `spawn_local` on a `LocalSet` you already have |
| Nested panic "runtime inside runtime" | `block_on` / `#[tokio::main]` inside an already-running runtime |
| Task outlived the request and used its cancel | Work that must survive needs its own token (`rust-backend` / `source-of-truth`) |
| Library pulls every Tokio feature | `features = ["full"]` on a lib |

## What this skill owns

| Own | Leave |
| --- | --- |
| Pin, runtime flavor, spawn / `JoinSet`, `select!`, time / fs / signal, mutex-across-await | `rust-idioms` spelling |
| | Router / extractors / `serve` (`rust-axum`) |
| | sqlx / Diesel / probes (`rust-backend`) |
| | What to assert (`rust-unit-tests`) |

## Hard rules

- Every task has a stop the caller can see: `JoinHandle`, `JoinSet`,
  or abort-on-drop you **named**. No fire-and-forget `tokio::spawn`
  in a library.
- `select!` branches must be **cancel-safe**, or use `biased;` and
  document the loss. Dropped branch must not drop a message on the
  floor.
- `std::Mutex` / `std::fs` / `std::thread::sleep` do **not** belong
  across `.await`. `tokio::sync::Mutex`, `tokio::fs`,
  `tokio::time::sleep`. CPU / blocking: `spawn_blocking`.
- Do not nest runtimes. No `block_on` inside `#[tokio::main]` /
  `#[tokio::test]`.
- `!Send` futures: make them `Send`, or `spawn_local` on a
  `LocalSet` the process already runs. Do not silently `spawn_local`
  in a multi-thread worker.
- Listen for `SIGINT` **and** `SIGTERM` (`tokio::signal`).
- `CancellationToken` (`tokio-util`) only if already a dep, or when
  several tasks share one cancel. Honor it. Do not add `tokio-util`
  for a single `JoinHandle`.

## Default shapes

Binary entry. Features you **use**, not `full`:

```toml
tokio = { version = "1", features = ["macros", "rt-multi-thread", "net", "signal", "time"] }
```

```rust
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let listener = tokio::net::TcpListener::bind(addr).await?;
    // HTTP: rust-axum
    Ok(())
}

async fn shutdown_signal() {
    let ctrl_c = tokio::signal::ctrl_c();
    #[cfg(unix)]
    let mut term = tokio::signal::unix::signal(
        tokio::signal::unix::SignalKind::terminate(),
    )
    .expect("install SIGTERM handler");
    tokio::select! {
        _ = ctrl_c => {}
        _ = term.recv() => {}
    }
}
```

`current_thread` for a CLI or `#[tokio::test]`. `rt-multi-thread` for
a service. Honor the flavor already in `Cargo.toml`.

## Do not add

| Need | Use | Do not add |
| --- | --- | --- |
| Async runtime | Tokio already there | `async-std` / `smol` beside it |
| New sync CLI | `rust-idioms` | Tokio as fashion |
| HTTP | `rust-axum` (axum) | hyper as the app server next to axum |
| Cancel fan-out | honor `tokio-util` | a second cancel crate |
| Blocking / CPU | `spawn_blocking` | a second thread pool beside Tokio |

## LLM traps — never generate these

- `features = ["full"]` on a library
- `tokio::spawn` with no handle in a library
- `std::Mutex` / `std::fs` / `sleep` across `.await`
- `block_on` inside `#[tokio::test]`
- `spawn_local` on the default multi-thread runtime
- `ctrl_c` only (misses Kubernetes `SIGTERM`)
- Restyling `async-std` / `smol` to Tokio as a drive-by
- Bumping Tokio 1.47 → 1.53 to unlock a line
- Adding Tokio to a 40-line sync CLI

## Do not

- Restyle a working `async-std` / `smol` crate into Tokio as a
  drive-by.
- Recopy `rust-axum` Router catalogs here.
- Recopy `rust-unit-tests` table policy here.
- Teach a Tokio internals encyclopedia (`mio`, `tracing` subscriber
  dump).
