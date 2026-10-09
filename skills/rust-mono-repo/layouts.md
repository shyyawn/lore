# Layouts

Canonical trees. Gate on the earn checklist in [SKILL.md](SKILL.md).

## One package (default)

Most 2024–2026 Rust products. Several binaries, one version.

```
repo/
  Cargo.toml
  Cargo.lock
  src/
    main.rs              # or lib.rs
    lib.rs               # when tests / a library exist
    bin/
      worker.rs          # extra binary of the same product
    billing.rs
    auth.rs
```

Shared code that must not leak: `pub(crate)` in this package. A second
binary is `src/bin/<name>.rs`, not a second package. Do **not** add
`libs/`, `common/`, `shared/`, or `utils/` as a bucket. The file is
the noun (`auth.rs`). Official: Cargo book *Package Layout*.

## Workspace

When crates version or publish on their own, or a proc-macro must be
its own package.

```
repo/
  Cargo.toml             # virtual: [workspace], no [package]
  Cargo.lock
  crates/
    auth/
      Cargo.toml         # auth
      src/lib.rs
    billing/
      Cargo.toml
      src/lib.rs
    api/
      Cargo.toml
      src/main.rs
```

Prefer **one extra package at a named directory**, not `services/` +
`libs/` ceremony. Most products never get here.

```toml
[workspace]
members = ["crates/auth", "crates/billing", "crates/api"]
resolver = "2"
```

Local deps:

```toml
# crates/api/Cargo.toml
[dependencies]
auth = { workspace = true }
```

```toml
# root Cargo.toml
[workspace.dependencies]
auth = { path = "crates/auth", version = "0.1.0" }
```

`version` on the path dep when `auth` publishes. Path-only when it
never does.

## Polyglot

```
repo/
  Cargo.toml             # Rust workspace or one package
  web/                   # JS — typescript-mono-repo, not a crate
  go.mod                 # Go — go-mono-repo, not a crate
```

One Lefthook, one Justfile, one `.vscode/launch.json` at the Git
root.
