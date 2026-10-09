# Domains

What to assert per kind of code. Shapes: [methods.md](methods.md).

## Pure domain / validation

Table every branch the function documents. Include empty, `None`,
overflow, unicode, and the error the caller is supposed to `matches!`.
Pass `now: Instant` into functions that care about "today" rather than
calling `SystemTime::now` inside.

Do not test that `len` works. Do not test unexported normalizers the
exported function already exercises.

## HTTP handlers (axum)

Pin and Router: `rust-axum`. Call the extractor-aware handler through
the `Router` (so `Path` / `State` run). A bare `async fn` call skips
extractors.

Assert status, the headers you own, and the decoded body. Do not
re-test service rules already covered in the domain module — the
handler test owns mapping (401 vs 404 vs 409) and routing.

`oneshot` / `tower::ServiceExt`. Do not listen a real port in a unit
test. Honor `axum-test` if already there.

Do not assert that the router matched a pattern you did not write.

## SQL / stores

Service tests take a fake store (in-memory map). That is the unit test.

The SQL itself is an **integration** test against a real engine
(`#[ignore]` or a `integration` feature): schema, constraints,
`RowNotFound` → `Error::NotFound`, unique violation →
`Error::AlreadyExists`, rollback. `sqlx::test` / testcontainers when
the crate already has them. SQLite in-process when the dialect is
SQLite.

Do not introduce `mockall` of the pool in new code. Do not unit test
the driver. Do not `format!` SQL in production just because a mock
made it easy.

## Filesystem and I/O

Production that accepts `impl AsyncRead` / `impl AsRef<Path>` is
testable. `tempfile` for writes. Path-jail: assert `../` is rejected.

Do not `std::fs::write("/tmp/test-...")`.

## JSON / codecs / parsers

Types with custom serde: round-trip table. Invalid UTF-8 / truncated
input as rows. proptest / `cargo fuzz` only if already tooled — then
commit crashing corpora.

Do not re-test `serde_json`.

## Concurrency / async contracts

Assert cancel mid-flight. Assert `Send` on spawned futures (a helper
that requires `T: Send` compiling is enough). Deadlock: a timeout that
**fails** the test, not a hang.

Do not `sleep` to "let the task run". `tokio::test` + notify.
`std::Mutex` across `.await` is a bug (`rust-100-mistakes-avoid` #55).
