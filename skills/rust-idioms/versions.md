# Rust 1.56 → now — what to write

Gate every row on `package.rust-version` (MSRV). Do not use a symbol
newer than that pin. Write the **After** form. `cargo clippy --fix` /
`cargo fix` is the backstop ([modernizers.md](modernizers.md)).

Skip a release that does not change source form (LLVM, tier, optimizer).

## 1.56 — edition 2021

| Before | After |
| --- | --- |
| `extern crate foo;` | drop it (2018+ prelude) |
| `foo/mod.rs` | `foo.rs` + `foo/bar.rs` |
| closure captures whole `self` | disjoint capture (edition 2021) |
| `array.iter().copied()` to for-loop an array | `for x in array` (`IntoIterator` for arrays) |
| Cargo resolver v1 on a 2021 crate | resolver v2 (edition default) |

`edition = "2021"` needs rustc 1.56. Do not emit 2015 `try!`.

## 1.58 — captured format identifiers

| Before | After |
| --- | --- |
| `format!("{}", name)` | `format!("{name}")` |
| `println!("{} {}", a, b)` | `println!("{a} {b}")` |

Keep positional args when the same value is printed twice in a
different order.

## 1.59 — destructuring assignment

| Before | After |
| --- | --- |
| `let tmp = a; a = b; b = tmp` | `(a, b) = (b, a)` |
| `let (x, y) = t; self.x = x` | `(self.x, self.y) = t` |

Inline `asm!` is stable here. Do not reach for it in application code.

## 1.63 — `thread::scope`, `rust-version`

| Before | After |
| --- | --- |
| `'static` spawn + `join` for borrows | `thread::scope(\|s\| { s.spawn(\|\| …) })` |
| MSRV only in README | `rust-version = "1.63"` in `Cargo.toml` |

`thread::scope` joins before it returns. Do not `mem::forget` a scope.

## 1.65 — `let-else`, GATs

| Before | After |
| --- | --- |
| `let x = match opt { Some(x) => x, None => return }` | `let Some(x) = opt else { return }` |
| trait associated type that needs a generic | GAT: `type Item<'a>` |
| `break` from a labeled block via a flag | `'label: { break 'label value }` |

`let-else` diverges on the right. Keep `if let` when the else is work.

## 1.70 — `OnceLock` / `OnceCell`

| Before | After |
| --- | --- |
| `lazy_static! { static ref X: T = … }` | `static X: OnceLock<T> = OnceLock::new()` then `get_or_init` (1.80: `LazyLock`) |
| `once_cell::sync::OnceCell` | `std::sync::OnceLock` |
| `is_terminal` crate | `std::io::IsTerminal` |

Honor `once_cell` if the MSRV is below 1.70. Do not add it on 1.70+.

## 1.74 — Cargo `[lints]`

| Before | After |
| --- | --- |
| `#![deny(clippy::all)]` in every crate | `[lints.clippy]` / `[lints.rust]` in `Cargo.toml` |
| `io::Error::new(Other, …)` | `io::Error::other(…)` |

Workspace lints inherit. Do not also `#![deny]` the same group.

## 1.75 — async fn in traits, RPITIT

| Before | After |
| --- | --- |
| `#[async_trait] async fn f(&self)` for static dispatch | `async fn f(&self)` on the trait |
| `-> impl Iterator` only on inherent fns | RPITIT: `-> impl Iterator` on the trait |

`dyn Trait` with async still needs a boxed future or the crate's
`async-trait`. Do not rip that.

## 1.77 — `c"…"`, `offset_of!`

| Before | After |
| --- | --- |
| `CStr::from_bytes_with_nul(b"a\\0")` for a literal | `c"a"` |
| `memoffset::offset_of!(T, field)` | `core::mem::offset_of!(T, field)` |

Profile `strip` defaults improved. Do not add a strip crate.

## 1.80 — `LazyLock` / `LazyCell`

| Before | After |
| --- | --- |
| `OnceLock` + `get_or_init(\|\| …)` as a singleton | `static X: LazyLock<T> = LazyLock::new(\|\| …)` |
| `once_cell::sync::Lazy` | `std::sync::LazyLock` |
| exclusive range only as `1..2` expr | `1..2` in patterns too |

`LazyLock` is for a value you always need. `OnceLock` stays when init
is fallible or late.

## 1.81 — `core::error::Error`, `#[expect]`

| Before | After |
| --- | --- |
| `std::error::Error` only (blocks `no_std`) | `core::error::Error` |
| `#[allow(unused)]` that must not go stale | `#[expect(unused)]` |
| `result.map_err(\|e\| { log(e); e })` | `inspect_err` then `?` |

## 1.82 — `&raw`, precise capturing

| Before | After |
| --- | --- |
| `ptr::addr_of!(x)` / `addr_of_mut!` | `&raw const x` / `&raw mut x` |
| `+ '_` / `Captures<'a>` tricks | `impl Trait + use<'a, T>` |
| `Option::map_or(true, \|x\| pred(x))` for none | `is_none_or(\|x\| pred(x))` |

## 1.85 — edition 2024, async closures

| Before | After |
| --- | --- |
| `edition = "2021"` on a 1.85+ **new** crate | `edition = "2024"` |
| `\|\| async { uses(&capture) }` | `async \|\| { uses(&capture) }` |
| `extern "C" { … }` | `unsafe extern "C" { … }` |
| `#[no_mangle]` | `#[unsafe(no_mangle)]` |
| `static mut` via `&` | `&raw mut` / `UnsafeCell`. `&` to `static mut` is deny |
| RPIT missing a lifetime | omit `use<>` (2024 captures all) or write `use<..>` to **limit** |
| `fn gen()` | rename; `r#gen` only if you must keep the ident |
| `std::env::set_var` in safe code | `unsafe { env::set_var }` (and don't, in tests prefer `temp_env` / process isolation) |

Migrate with `cargo fix --edition`. Prefer 2024 drop-order semantics
on a 2024 crate; the fixer is conservative. Prelude now has `Future`
/ `IntoFuture` — drop those imports.

Let chains on edition 2024. Below 1.88, they are edition-gated.

## 1.86 — trait upcasting

| Before | After |
| --- | --- |
| `as_foo()` helper to go `dyn Bar` → `dyn Foo` | coerce `dyn Bar` to `dyn Foo` when `Bar: Foo` |

## 1.87 — pipes, `extract_if`

| Before | After |
| --- | --- |
| `os_pipe` / `nix::unistd::pipe` for an anonymous pipe | `std::io::pipe()` |
| drain+reinsert to drop matching `Vec` elems | `v.extract_if(.., \|x\| pred(x))` |

## 1.88 — let chains on all editions

| Before | After |
| --- | --- |
| nested `if let` on edition 2021, MSRV 1.88+ | `if let Some(x) = a && let Some(y) = b` |
| `#[naked]` | `#[unsafe(naked)]` |

## 1.95 — `if let` match guards

| Before | After |
| --- | --- |
| nested `if let` inside a `match` arm | `Some(x) if let Ok(y) = parse(x) => y` |

## 1.96 — `assert_matches!`

| Before | After |
| --- | --- |
| `matches!(got, Pat)` plus a panic | `assert_matches!(got, Pat)` |
| `core::ops::Range` as the new range type unasked | `core::range` only when you opted into the new module |

Honor `assert_matches` crate if MSRV is below 1.96. Do not add it on
1.96+.

## 1.99 — parts, workspace features

| Before | After |
| --- | --- |
| `Vec` → ptr/len/cap via `mem::take` tricks | `Vec::into_parts` / `from_parts` |
| workspace `default-features` stuck on | edition 2024 member: `serde = { workspace = true, default-features = false }` |

Tests: `rust-unit-tests`. When `rust-version` still says 1.84, keep
edition 2021 and 1.84 APIs.
