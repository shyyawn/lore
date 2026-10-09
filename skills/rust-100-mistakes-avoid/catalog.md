# Catalog

One-line **2026 action** per row. Read `Cargo.toml` first. Do not expand
these into essays.

## Code and crate organization

| # | Title | 2026 action |
| --- | --- | --- |
| 1 | Fighting the borrow checker with clones | Restructure. Clone at an owned boundary you named. Not on every call. |
| 2 | Nested `if` / `match` pyramids | Happy path left. `let-else` (1.65+). Early `return`. |
| 3 | Hidden init | No `LazyLock<Client>` you own as process control flow. Construct in `main`. |
| 4 | Getters and setters for every field | Public fields unless an invariant needs a method. No Java-style get/set. |
| 5 | Trait pollution | Discover abstractions. Do not invent producer traits "for mockall". |
| 6 | Trait on the producer side | Consumer-side traits, methods that consumer needs. |
| 7 | Returning `impl Trait` / `dyn` unasked | Return the concrete type. Accept a trait. |
| 8 | `dyn Any` / untyped `Box<dyn Error>` in a lib | A type or `thiserror`. `Any` only when the domain is truly any. |
| 9 | Generics to look modern | Generics for containers and helpers. Need two+ concrete uses. |
| 10 | Over-generic APIs | Do not parameterize a crate on `R: Runtime` for one tokio. |
| 11 | Builder on an internal type | Public crate ABI: builder OK. Internal: options struct. |
| 12 | Project misorganization | Follow `rust-idioms` `architecture.md`. No hexagonal folders for a small crate. Internals: `rust-backend`. |
| 13 | Utility modules | No `util` / `common` / `helpers`. Name the noun. |
| 14 | Module name collisions | Last path element is the name. Do not collide with `std` (`io`, `fmt`) or call it `util`. |
| 15 | Missing docs / lint allow | Exported names get a rustdoc line. No `#[allow(clippy::all)]`. `[lints]` in Cargo.toml (1.74+). |

## Data types and ownership

| # | Title | 2026 action |
| --- | --- | --- |
| 16 | `clone()` as escape | First honest ownership. Clone when the type must outlive the borrow. |
| 17 | `to_string()` / `into()` soup | Keep `&str` until you store. `to_owned` at that edge. |
| 18 | `Rc<RefCell<_>>` as default share | Single-thread GUI: maybe. Services: `Arc<Mutex<_>>` or don't share. |
| 19 | Interior mutability to dodge `&mut self` | `&mut self` first. `Cell` / `RefCell` / `Mutex` when the API is honest. |
| 20 | Copy of a large struct | `Copy` is for bytes. Large or mutating: move or `&`. |
| 21 | `Vec` vs slice | Accept `&[T]`. Own a `Vec` when you store. |
| 22 | Empty vs missing | `Option<Vec<_>>` only when missing ≠ empty. Else `Vec` / `&[T]`. |
| 23 | Indexing when iterating | `for x in &v`. Index when the index is the domain. |
| 24 | `collect::<Vec<_>>()` then iterate | Keep the iterator. Collect when you need random access or a return. |
| 25 | HashMap default hasher for untrusted keys | `std` hasher is fine internally. Untrusted keys: a hash-DoS-aware hasher if the crate already picked one. Do not invent. |
| 26 | `unwrap` on `Option` after you checked | `let Some(x) = opt else { … }`. No `is_some` + `unwrap`. |
| 27 | Sentinel values (`-1`, `""`) | `Option` / `NonZero*` / a newtype. Invalid states unrepresentable. |
| 28 | `float` for money | Integer cents or a decimal type. Never `==` on money floats. |
| 29 | Stringly typed IDs | Newtype (`struct UserId(String)`) once two ID kinds exist (`identity`). |
| 30 | `as` casts | `From` / `TryFrom`. `as` only for the documented numeric/raw cases. |

## Control flow and strings

| # | Title | 2026 action |
| --- | --- | --- |
| 31 | Nested `if let` on 1.88+ / edition 2024 | Let chains. Not `if (let …)`. |
| 32 | `match` + inner `if let` on 1.95+ | `if let` guard on the arm. |
| 33 | `loop { break }` that is a `while let` | `while let`. `loop` when you need labels or mixed exits. |
| 34 | Bytes vs chars | `len()` is bytes. `chars()` / `char_indices()` for Unicode. Do not index UTF-8 as characters. |
| 35 | `format!("{}{}")` in a hot loop | `Write` to a `String` / `fmt::Write`. `{ident}` in formats (1.58+). |
| 36 | `Path` as `String` | `Path` / `PathBuf`. `OsStr` at the OS edge. |

## Functions, traits, lifetimes

| # | Title | 2026 action |
| --- | --- | --- |
| 37 | Lifetimes you can elide | Elide. Write `'a` when two inputs / output need a relationship. |
| 38 | `'static` to make it compile | `'static` means outlives the program (or owned). Not "I gave up". |
| 39 | `async fn` in a trait via `async-trait` on 1.75+ static | Bare `async fn`. Keep `#[async_trait]` for `dyn`. |
| 40 | `unsafe` without a comment | `// SAFETY:` names the invariant next to the block. |
| 41 | `unsafe fn` body as one big unsafe | `unsafe_op_in_unsafe_fn` (2024 default). Tiny `unsafe { }` inside. |
| 42 | `&` to `static mut` | Deny on 2024. `&raw mut` / `UnsafeCell`. Prefer not to have `static mut`. |
| 43 | `extern "C"` without `unsafe` on 2024 | `unsafe extern "C"`. |
| 44 | `unwrap` of a lock | `expect` with the poison policy, or handle `PoisonError`. Name it. |
| 45 | Drop / panic in Drop | `Drop` does not panic. No fallible close only in Drop — return it at the API. |

## Error management

| # | Title | 2026 action |
| --- | --- | --- |
| 46 | Panicking for user errors | Libraries return `Result`. `panic` / `unreachable` for bugs only. The binary owns exit. |
| 47 | Ignoring when to wrap | Wrap at the boundary that knows context (`thiserror` / `anyhow::Context`). Lowercase, no trailing punctuation. |
| 48 | `matches` on errors by string | `matches!` / `assert_matches!` on the enum. Downcast `anyhow` only at the binary edge. |
| 49 | Comparing `err.to_string()` | Never. Typed errors. |
| 50 | Handling twice | Log *or* return, not both, except at the process boundary. |
| 51 | Swallowing | `let _ =` on a `Result` is a bug unless the API documents it. |
| 52 | `Box<dyn Error>` in a published lib | `thiserror`. `anyhow` in binaries. Honor the crate. |

## Concurrency and async

| # | Title | 2026 action |
| --- | --- | --- |
| 53 | Thinking more tasks are faster | Measure. I/O-bound vs CPU-bound. `spawn_blocking` for CPU/sync. |
| 54 | Mutex vs channel | Mutex for shared state. Channel for ownership / signaling. Not both on the same data. |
| 55 | `std::Mutex` across `.await` | `tokio::sync::Mutex` (or don't hold across await). Std mutex across await deadlocks the runtime. |
| 56 | Unbounded `spawn` per request | Bound with a semaphore / `JoinSet`. No unbounded spawn in a library. |
| 57 | Request cancel dropped | Honor `CancellationToken` / dropped handle. Do not ignore cancel. |
| 58 | Work that must outlive the request uses the request token | Detach with a token you own. Do not use the HTTP cancel for "send this email". |
| 59 | `tokio::spawn` with no handle | Visible lifetime: `JoinHandle`, `JoinSet`, or shutdown. |
| 60 | `!Send` future spawned on a multi-thread runtime | Make it `Send`, or `spawn_local` on a local set you already have. Do not silently `spawn_local` in a worker. |
| 61 | `block_on` inside async | Never nest runtimes. `spawn_blocking` for sync I/O. |
| 62 | `select!` without cancel-safe futures | Use cancel-safe ops, or `biased;` + document. Dropped branch must not lose data. |
| 63 | `Rc` in tokio tasks | `Arc`. `Rc` is `!Send`. |
| 64 | Copying a `JoinHandle` expectation | You cannot copy it. Abort vs await — pick one. |
| 65 | Data races assumed solved by `&` | `&` is aliasing. Mutability + threads: mutex or ownership. |

## Standard library and I/O

| # | Title | 2026 action |
| --- | --- | --- |
| 66 | `std::fs` in async tokio | `tokio::fs` or `spawn_blocking`. Sync fs on the runtime stalls it. |
| 67 | `unwrap` on `from_utf8` of untrusted data | `from_utf8` / `to_str` `Result`. |
| 68 | `env::set_var` in tests on 1.85+ | It is `unsafe`. Prefer process-isolated tests / the crate's env helper. |
| 69 | `lazy_static` / `once_cell` on 1.80+ | `OnceLock` / `LazyLock` (`rust-idioms`). |
| 70 | Time: `SystemTime` math | `Instant` for elapsed. `SystemTime` for wall clock. |
| 71 | JSON via string concat | `serde`. Do not `format!("{{\"a\":{}}}")`. |
| 72 | SQL via `format!` | Bound params (`$1`, `?`). Never interpolate user input. |
| 73 | Opening a pool per request | One pool. Construct in `main`. Ping on ready, not on live. |
| 74 | Not closing / leaking streams | `AsyncRead` consumed. `hyper` bodies. `Drop` is not a substitute for `shutdown`. |
| 75 | Ignoring HTTP error status | Check `status.is_success()`. `reqwest` `error_for_status`. |
| 76 | No timeout on HTTP / DB | Client builder / `tokio::time::timeout`. No unbounded `get`. |

## Testing

| # | Title | 2026 action |
| --- | --- | --- |
| 77 | Hiding unit tests behind integration | `tests/` is the public API. Unit tests next to the code. Slow suite: `#[ignore]` or a feature. |
| 78 | `unwrap` as the assertion | `assert!` / `assert_eq!` / `assert_matches!` (1.96+). `unwrap` in tests only when the rest of the case is meaningless. |
| 79 | Sleeping to wait | No `sleep` to wait for a task. Notify / ready channel / `tokio::test` + timeout fail. |
| 80 | Not using tables | Table variants. Do not copy-paste cases. |
| 81 | Mocking a type you own | Fake at the consumer trait. No 20-method `mockall`. |
| 82 | Asserting log line text | Brittle. Assert the return / error. |
| 83 | Wall-clock in logic | Pass `Instant` / a clock argument. Do not call `SystemTime::now` deep in code you need to freeze. |
| 84 | `cargo test` only the happy path | Error paths in the table. `#[should_panic]` only for true panics (bugs), not `Result`. |
| 85 | Ignoring `tests/` compile | Integration tests see only the public API. Do not `mod` private units from `tests/`. |

## Cargo and crates

| # | Title | 2026 action |
| --- | --- | --- |
| 86 | Features that change default API | Features add. Default features stay compilable. Do not use features as `cfg` spaghetti for one binary. |
| 87 | `default-features = false` on a workspace inherit, pre-1.99 2024 | Honor edition 2024 + 1.99 override. Earlier: the inherit wins — don't pretend. |
| 88 | Path deps of crates.io copies | `path` + `version` when you publish. Path-only is for unpublished workspace members (`rust-mono-repo`). |
| 89 | `unwrap` in `build.rs` | `Result` in `build.rs` + `?`. Panic only for a broken build environment. |
| 90 | Micro-optimizing without a profile | `cargo flamegraph` / `perf` first. Do not `unsafe` for speed unasked. |
