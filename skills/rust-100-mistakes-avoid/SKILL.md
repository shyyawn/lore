---
name: rust-100-mistakes-avoid
description: >-
  Reviews and rewrites Rust against a catalog of common mistakes still
  in force in 2026 (clone-as-escape, Result swallowing, Send on spawn,
  unsafe without SAFETY, unwrap in libraries, Cargo features). Use when
  reviewing or generating Rust; when the user mentions common Rust
  pitfalls, Rust mistakes, or avoiding Rust mistakes. Overlay on
  rust-idioms.
---

# Rust 100 mistakes (2026 overlay)

Numbered rows: [catalog.md](catalog.md). Language, edition, clippy,
OnceLock, AFIT: `rust-idioms`. Layout: `rust-idioms` `architecture.md`.
Internals: `rust-backend`. Aggregates: `rust-ddd`. Tests:
`rust-unit-tests`. This skill is the don't-do-this review. Keep actions
to the catalog lines.

Sources: Effective Rust, Rust API Guidelines, clippy correctness,
pretzelhammer lifetime notes. Not their trees. Not a Clippy dump.

## First step

1. Read `Cargo.toml` (`edition`, `rust-version`). Target that MSRV.
   Do not bump it.
2. Apply [catalog.md](catalog.md) against the diff (or the files you
   are writing).
3. Catalog actions are 2026 defaults. If MSRV is older, use the
   `rust-idioms` substitute (`OnceLock` not `LazyLock`, nested `if let`
   not let chains, …).

## Review workflow

Copy this checklist and tick it against the Rust you are writing or
reviewing.

```
Rust 100 (high-frequency):
- [ ] No unwrap in libraries; ? + typed errors; log or return (#46–52)
- [ ] No clone() to silence borrows; no Rc<RefCell> as default share (#16–20)
- [ ] Traits at the consumer; no util module (#5–8 #13)
- [ ] Every spawn has a join/cancel; Send on the future (#59–62)
- [ ] unsafe has // SAFETY:; no & to static mut on 2024 (#40–45)
- [ ] sqlx/reqwest timeouts; shutdown visible (#73–76)
- [ ] Tests: no sleep-to-wait; no unwrap as the spec (#77–85)
```

Fix in place. Do not add comments that only restate the catalog title.

## LLM traps — never generate these

- `unwrap` / `expect` in library code (#46)
- `clone()` as the borrow-checker escape (#16)
- `Rc<RefCell<_>>` for default shared state (#18)
- `util` / `common` / `helpers` modules (#13)
- `tokio::spawn` in a library with no handle (#59)
- `unsafe { … }` without `// SAFETY:` (#40)
- `err.to_string() == "…"` (#49)
- `#[allow(clippy::all)]` (#15)
- `lazy_static` on 1.80+ (#12)

## Do not

- Expand catalog rows into essays, examples, or extra commentary.
- Duplicate `rust-idioms` catalogs (`versions.md`, `modernizers.md`,
  edition 2024). Do not recopy `rust-tokio` / `rust-axum` /
  `rust-tauri` / `rust-egui` / `rust-gpui` / `rust-gpui-kit`.
- Restyle unrelated files in the name of a catalog pass.
