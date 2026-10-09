---
name: rust-unit-tests
description: >-
  Writes, reviews, and restyles Rust tests using 2024–2026 cargo test
  (table-driven, tokio::test, assert_matches, proptest / fuzz, what to
  skip). Use when writing, editing, reviewing, or generating Rust tests;
  when the user mentions cargo test, rstest, insta, proptest, mockall,
  coverage, or flaky Rust tests. Overlay on rust-idioms.
---

# Rust unit tests 2026

Write tests cargo already covers. Language and layout: `rust-idioms`.
Don't-do-this review: `rust-100-mistakes-avoid` (#77–85). Patterns:
[methods.md](methods.md). Per-domain: [domains.md](domains.md). Kit
runner: `git-repo-setup-rust`. Runtime: `rust-tokio`. HTTP:
`rust-axum`.

## First step

1. Read `Cargo.toml` (`edition`, `rust-version`, `rstest` / `tokio` /
   `insta` / `proptest`). Target that pin. Do not bump it to unlock a
   test API.
2. Match existing test files (`#[cfg(test)]` in the module vs
   `tests/*.rs`, `rstest` or not).
3. If a more specific owner already has this, **stop**.

| Detect | Follow |
| --- | --- |
| `cargo-nextest` already the CI runner | Honor nextest. Same tests. |
| `insta` already in the crate | Honor snapshots. Do not add expect-test next to it |
| Playwright / browser journeys | `e2e-tests` |

| `rust-version` | Always use | Not yet |
| --- | --- | --- |
| 1.96+ | `assert_matches!` | — |
| 1.85–1.95 | edition 2024 test drop order; `async \|\|` in tests if 1.85+ | `assert_matches!` |
| 1.75–1.84 | `async fn` in test traits; `tokio::test` | edition 2024 |
| 1.56–1.74 | `#[test]`, `#[should_panic]`, `cargo test` | AFIT helpers |

Do not add rstest / insta / proptest / mockall to a crate that does
not already use them. New files stay std `#[test]`.

## After every test edit

```bash
cargo fmt -- <files>
cargo test -p <package>
```

Honor `cargo nextest run` if that is already CI. A test that only
passes alone is not done. `-- --test-threads=1` is a flake check, not
the default.

## What to test

Assert behaviour the type system cannot. Prefer one test of the public
result over five tests of the private path that produced it.

| Test | Why |
| --- | --- |
| Business rules, validation, state machines | This is the suite. Table every variant. Aggregates: `rust-ddd`. |
| Error classification | `matches!` / `assert_matches!` (1.96+). Not-found vs conflict vs internal. |
| Boundaries | empty, `None` vs empty `Vec`, 0, invalid UTF-8, duplicate keys |
| Cancel / timeout | Honor cancel mid-flight, not only before the call. |
| `Send` + `'static` on spawned futures | Compile-fail or a typed spawn. Race is still a bug. |
| Parsers, codecs, validators | Table the known cases. **proptest / fuzz** the rest if already tooled. |
| Security-sensitive paths | authz allow/deny, path-jail, webhook signature, IDOR |
| Idempotency / retries | Second call does not double-apply. Permanent vs retryable. |
| Custom `Serialize` / `FromStr` | Round-trip. |
| SQL that encodes rules | Unique, `RowNotFound` mapping, transaction rollback. Integration, not a mock driver. |
| HTTP contract the client depends on | Status, extractors, headers you own. Not axum. |

## What not to test

| Skip | Why |
| --- | --- |
| Getters, field assignment, `new` that only stores deps | The type system already did. |
| Generated code (`sqlx::query!` expand, prost, clap derive) | You do not own it. |
| Std / tokio / axum internals | Do not prove `serde_json` or the router works. |
| One-line wrappers around a library | Test your mapping, not their client. |
| Unexported helpers already covered by the public API | Lock the API, not the helper name. |
| That a mock was called, when the return value already proves it | Interaction tests couple to implementation. |
| Log / span text as the spec | Brittle. |
| Exact timestamps | Inject a clock, or assert order/delta, or don't. |
| 100% coverage, every `?`, every `Drop` | Coverage is a lamp, not a goal. |
| `main` wiring | Test the functions `main` calls. |
| Third-party retry / HTTP clients | Test *your* classification of retryable. |

Do not invent tests to move a coverage number. Do not skip a table case
because "that can't happen" if the function accepts the input.

## Review workflow

Copy this checklist against the tests you write or review.

```
Rust tests:
- [ ] Public behaviour, not private helpers / mockall call order
- [ ] Table for variants; separate #[test] when setup diverges
- [ ] matches! / assert_matches! — no err.to_string()
- [ ] tokio::test for async; no block_on in a #[test] that already is async
- [ ] No sleep to wait; notify or a timeout that fails
- [ ] Fakes at consumer traits; no 20-method mockall
- [ ] tempfile / tempdir — no /tmp/foo
- [ ] Parser tables + proptest/fuzz only if already tooled
- [ ] Integration in tests/ or #[ignore], not hidden unit tests
```

Fix in place. Do not add comments that restate the table `name`.

## When it breaks

| Symptom | Usually means |
| --- | --- |
| Passes alone, fails in `cargo test` | Shared `LazyLock`, env, or a temp path collision. |
| Flaky around a timer / sleep | Real clock. Notify, or fake time if the crate already has it. |
| `undefined: assert_matches` | MSRV below 1.96. `matches!` + `panic` / honor the crate. |
| `spawn` panics `!Send` | Future captured `Rc` / `&`. `Arc` or don't spawn. |
| Deadlock in `tokio::test` | `std::Mutex` across `.await`, or a nested `block_on`. |
| Coverage gap on a `match` / error path | Missing table row, not a new mock. |
| `tests/foo.rs` cannot see `crate::bar` | Integration tests see the public API only. Unit test the private path. |

## LLM traps — never generate these

- `std::thread::sleep` / `tokio::time::sleep` to "wait for a task"
- rstest / insta / proptest / mockall / pretty_assertions added to a
  crate that does not already use them
- `err.to_string() == "…"`, `format!("{err}")` as the spec
- `mockall` of a 15-method store the production type defined
- `unwrap()` as the only assertion
- `#[should_panic]` for a `Result::Err` (assert the `Err`)
- Hardcoded `/tmp/...` — `tempfile`
- Tests of generated sqlx / prost / clap output
- `cargo test --release` as the default gate
- Bumping `rust-version` to unlock `assert_matches!`

## Do not

- Rip out working rstest / insta / googletest. New files stay on that
  crate's style, or std `#[test]` if none.
- Hide unit tests behind `tests/` integration or a feature flag.
- Restyle unrelated production code in the name of a test pass.
- Chase 100% coverage or add tests that only satisfy a linter.
