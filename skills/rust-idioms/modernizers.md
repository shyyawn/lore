# cargo fix / clippy --fix (Rust 1.56+)

Write these forms directly. The tools are the backstop. Version meaning
of each rewrite: [versions.md](versions.md).

```bash
cargo fmt -- <files>
cargo clippy --fix --allow-dirty -p <package>
cargo fix --lib --allow-dirty -p <package>   # rustc suggestions
# edition bump the crate already chose:
cargo fix --edition
```

`--allow-dirty` is for the agent working tree. Humans commit first.
Do not `--allow-no-vcs`. Do not bump `edition` / `rust-version` to
make a lint apply.

Clippy `--fix` does not cascade every lint in one pass. Re-run until
clean. rustfmt after clippy — clippy can restyle.

Gate on MSRV. A 1.70 CI must not apply `LazyLock`.

## Edition

| Tool | Before | After |
| --- | --- | --- |
| `cargo fix --edition` (2021) | 2018 idents / prelude | 2021 disjoint capture, array `IntoIterator` |
| `cargo fix --edition` (2024) | `extern "C"`, `#[no_mangle]`, `fn gen` | `unsafe extern`, `#[unsafe(no_mangle)]`, `r#gen` |
| `keyword_idents_2024` | ident `gen` | rename (prefer) or `r#gen` |
| `impl_trait_overcaptures` | RPIT that would capture more in 2024 | insert `use<..>` to preserve, or accept 2024 capture |

The 2024 fixer preserves behavior. On a crate that **is** 2024, prefer
the new drop order and `use<>` omission rather than the conservative
insert.

## Stdlib replacements

| Lint / habit | Before | After |
| --- | --- | --- |
| `lazy_static` (1.70 / 1.80) | `lazy_static! { static ref X }` | `OnceLock` then `LazyLock` |
| `once_cell` (1.70 / 1.80) | `once_cell::sync::{OnceCell, Lazy}` | `std::sync::{OnceLock, LazyLock}` |
| `memoffset` (1.77) | `offset_of!(T, f)` | `core::mem::offset_of!(T, f)` |
| `ptr::addr_of` (1.82) | `ptr::addr_of!(x)` | `&raw const x` |
| `async-trait` (1.75, static) | `#[async_trait]` | `async fn` on the trait |
| `assert_matches` crate (1.96) | `assert_matches::assert_matches!` | `std::assert_matches!` |

Honor the crate if MSRV is below the row. Do not add it on that pin.

## Clippy (write these; `--fix` covers many)

| Before | After |
| --- | --- |
| `x == true` | `x` |
| `if let Some(x) = y { Some(x) } else { None }` | `y` |
| `opt.unwrap_or(0)` on Default | `unwrap_or_default()` |
| `v.clone().into_iter()` | `v.into_iter()` when `v` is done |
| `for i in 0..v.len() { let x = v[i]; }` | `for x in &v` |
| `vec![].iter()` | empty iterator / `std::iter::empty` |
| `format!("{}", x)` | `x.to_string()` / `{x}` |
| `Err(e) => return Err(e)` | `?` |
| `ok.unwrap()` after `is_ok` | `let Ok(x) = ok else { … }` (1.65+) |
| `unsafe { *p }` without comment | `// SAFETY:` + the invariant |

Do not `#[allow(clippy::all)]`. `[lints.clippy]` in Cargo.toml (1.74+).
`clippy::correctness` is not optional.

## rustfmt

`cargo fmt` is the format gate. Honor `rustfmt.toml` if present. Do
not add a 40-key `rustfmt.toml` to look modern. Style edition (1.85+,
edition 2024 crates): `style_edition = "2024"` only when the crate
already set it or you are migrating edition **and** format together
on request.
