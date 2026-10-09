---
name: rust-mono-repo
description: >-
  Structures Rust monorepos: one package (src/main.rs or src/lib.rs) by
  default, a Cargo workspace only when crates version or publish
  independently or a second package appears. Use when the repo has more
  than one Cargo.toml, a [workspace] table, or the user mentions Rust
  monorepo, Cargo workspace, virtual manifest, or splitting a crate.
  Overlay on rust-idioms. Do not add Bazel or cargo-make as the workspace.
---

# Rust monorepo 2026

How many `Cargo.toml` files, and whether to add `[workspace]`. Language
and flatten layout: `rust-idioms`. Inside a service: `rust-backend`.
Hooks/CI recipes: `git-repo-setup-rust`. Trees: [layouts.md](layouts.md).

Sources: Cargo book *Workspaces*, `cargo new` / `cargo init --workspace`.
Not Nx, Turborepo, or Bazel for a new app.

## First step

1. Count `Cargo.toml` files and look for `[workspace]`.
2. Match the shape that is already there. Do not split a working single
   package into many as a drive-by.
3. Honor `[workspace.package]` / `[workspace.dependencies]` if present.

## Earn a second package

Default is **one package** for the whole Git repo (`src/main.rs`,
maybe `src/bin/`). Tick **yes** on at least two, or stay on one
`Cargo.toml`.

```
Earn a second Cargo.toml:
- [ ] Independent version / tag (library consumers pin 1.2.3)
- [ ] Independent publish (crates.io or another Git repo must depend)
- [ ] Different `rust-version` or a dependency the rest of the repo must not take
- [ ] A binary that must not import the rest of the tree (proc-macro, cdylib)
```

Two HTTP services that ship together are **modules** (or `src/bin/`),
not packages. `pub(crate)` already stops outsiders. That is the
boundary until you publish.

`src/bin/<name>.rs` is still **one** package. Do not earn a workspace
for a second binary.

## Choose a layout

| Situation | Layout |
| --- | --- |
| One product, several binaries | One package — `src/bin/` + `rust-idioms` `architecture.md` |
| Library + binary of the same product | One package: `src/lib.rs` + `src/main.rs` |
| Lockstep crates (proc-macro + lib, two publishable crates) | Workspace + `[workspace.dependencies]` |
| Published crates, most people work on one | Workspace; members list only those crates |
| Rust + JS / Go in one Git repo | One Cargo workspace (or one package) + the other language overlay. One `.vscode/launch.json` at the Git root (`git-repo-setup` debug.md) |
| Hermetic polyglot at Google/Uber scale | Bazel (`rules_rust`). Do not invent for a greenfield app |

Trees: [layouts.md](layouts.md).

## Workspace

Virtual manifest at the Git root (`[workspace]` with `members`, no
`[package]`). Real packages live in named directories.

```toml
[workspace]
members = ["crates/auth", "crates/billing"]
resolver = "2"

[workspace.package]
edition = "2024"
rust-version = "1.99"
license = "MIT OR Apache-2.0"

[workspace.dependencies]
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

Members inherit with `edition.workspace = true` and
`tokio.workspace = true`. Edition 2024 + rustc **1.99+**: a member may
set `default-features = false` on an inherited dep
(`rust-idioms` `versions.md`). Earlier: the workspace default wins.

```bash
cargo new crates/auth --lib
cargo test --workspace
cargo clippy --workspace --all-targets
```

Path deps for unpublished members. Publishable members: `path` +
`version`. Do not `replace` crates.io copies of in-repo members —
they **are** the members.

## Hard rules

- One Git repo may still be one package. "Monorepo" ≠ many
  `Cargo.toml`s.
- Name directories for the **noun** (`crates/auth`). No `libs/`,
  `common/`, `shared/`, `utils/` buckets (`rust-idioms`).
- `pub(crate)` is per-package. A sibling package **cannot** see
  another's `pub(crate)`. Shared-and-private stays in the **one**
  package until another crate must import it as `pub`.
- Do not nest a package under a path that is already a member's
  source (broken targets).
- One `Cargo.lock` at the workspace root for binaries/apps. Libraries
  that publish may still commit it in this repo if the workspace
  already does — honor.
- Features: `[workspace.dependencies]` pins version. Features stay on
  the member that needs them. Do not turn the workspace into a feature
  matrix for one binary.

## After every layout edit

```bash
cargo fmt --all
cargo clippy --workspace --all-targets
cargo test --workspace
```

Each published crate must also build with only its `Cargo.toml`
deps (no accidental reliance on a sibling's `pub(crate)`).

## Review workflow

```
Rust monorepo:
- [ ] One Cargo.toml unless the earn checklist passed
- [ ] src/bin for extra binaries of the same product, not a workspace
- [ ] Virtual manifest + workspace.dependencies when 2+ packages
- [ ] Noun directories; no crates/shared, utils, common
- [ ] path+version for publishable members
- [ ] One .vscode/launch.json at the Git root
- [ ] Polyglot JS/Go is those overlays, not a crate per frontend package
```

## LLM traps — never generate these

- A `Cargo.toml` per binary that ships together (`src/bin` exists)
- Splitting `src/` into crates so two services "look like microservices"
- A `libs/`, `common/`, `shared/`, or `utils/` directory as the place
  shared code goes
- Nx / Turborepo / Bazel on a new Rust app
- `replace` in `[patch]` for in-repo members
- Two `Cargo.lock` files in one workspace
- `default-features = false` on a workspace inherit below edition
  2024 + 1.99 and assuming it works

## Do not

- Restyle a working single-package repo into a workspace as a drive-by.
- Teach Bazel unless the repo already has `WORKSPACE` / `MODULE.bazel`.
- Duplicate `rust-idioms` `architecture.md` here.
