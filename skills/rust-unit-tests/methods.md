# Methods

Canonical shapes. Gate symbols on `rust-version` ([SKILL.md](SKILL.md)).
Domain recipes: [domains.md](domains.md).

## Files

- Unit: `#[cfg(test)] mod tests` at the bottom of `foo.rs`, or
  `foo/tests.rs` as a submodule. Sees private items.
- Integration: `tests/*.rs`. Public API only. One crate per file
  (Cargo). Share helpers via `tests/common/mod.rs` — not a
  `dev-dependency` util crate unless the workspace already has one.
- Doc tests: rustdoc examples that compile. They are tests. Keep them
  short.
- Fixtures: `tests/fixtures/` or `include_str!`. Fuzz / proptest
  shrinking artifacts stay generated — gitignore unless the crate
  already commits corpus.

## Table-driven

Default for more than one input/output pair. Separate `#[test]`
functions when setup, teardown, or assertions diverge.

```rust
#[test]
fn parse_table() {
    struct Case {
        name: &'static str,
        in_: &'static str,
        want: Result<i32, ParseError>,
    }
    let cases = [
        Case { name: "empty", in_: "", want: Err(ParseError::Empty) },
        Case { name: "ok", in_: "7", want: Ok(7) },
    ];
    for c in cases {
        let got = parse(c.in_);
        assert_eq!(got, c.want, "{}", c.name);
    }
}
```

- Case name is a stable id. It shows up in the panic.
- 1.96+: `assert_matches!(got, Err(ParseError::Empty))` when the `Err`
  payload is not `PartialEq`.
- Honor `rstest` / `#[rstest]` if the crate already tables that way.
  Do not add rstest to introduce tables.
- Do not table-ize unrelated cases that share no fields.

## Async

```rust
#[tokio::test]
async fn loads_item() {
    let store = MemStore::default();
    store.save(Item::fixture()).await.unwrap();
    let got = store.get("1").await.unwrap();
    assert_eq!(got.id, "1");
}
```

- `#[tokio::test]` only when the crate already depends on tokio.
  Else an `async` test helper the crate uses (`pollster`, `futures::
  executor`) — honor it. Do not add tokio as a test-only runtime
  beside `async-std`.
- `multi_thread` only when the test needs it. Default current-thread.
- No `block_on` inside `#[tokio::test]`.

## Helpers

```rust
fn eq<T: PartialEq + std::fmt::Debug>(got: T, want: T) {
    assert_eq!(got, want);
}
```

Keep helpers in the test module that uses them. Third copy → same
module unexported fn, not a `test_utils` crate.

## Isolation

| Need | Use |
| --- | --- |
| Temp files | Honor `tempfile`. Do not add it as a drive-by. No hardcoded `/tmp/foo`. |
| Env vars | Process-isolated test, or the crate's `temp-env`. Do not `env::set_var` on edition 2024 without `unsafe` and a restore. |
| Time | Argument `now: Instant` / a clock trait at the consumer. |
| Ready | A oneshot / notify. Not `sleep`. |

`cargo test` runs tests in parallel across crates and inside a crate.
No process globals without a mutex the test owns.
