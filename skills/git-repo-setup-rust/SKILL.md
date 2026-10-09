---
name: git-repo-setup-rust
description: >-
  Rust overlay for git-repo-setup: rustfmt, clippy, cargo test, Rust
  gitignore, rust-toolchain.toml, Cursor/VS Code/Zed CodeLLDB
  launch.json. Use when bootstrapping or retrofitting Git hooks / just
  / Make / Lefthook in a Rust crate, or when the repo has Cargo.toml,
  Cargo.lock, *.rs, or the user asks to debug Rust in Zed.
---

# Git repo setup — Rust

Follow `git-repo-setup` for the kit (init, Lefthook, mise, just/Make,
ignore basics, debugger). This file fills the **Rust** commands and
[debug.md](debug.md). Language idioms stay in `rust-idioms`. How to
write tests stays in `rust-unit-tests`. Several `Cargo.toml` files or
a `[workspace]`: `rust-mono-repo`.

## First step

1. Apply `git-repo-setup` (new vs existing, one hook manager, one task
   runner).
2. Read `Cargo.toml` (`edition`, `rust-version`) and
   `rust-toolchain.toml` / mise `rust`. Do not bump them to unlock a
   linter.
3. If there is more than one `Cargo.toml`, stop and follow
   `rust-mono-repo` for workspace vs one package before writing
   Just/Lefthook recipes.

Polyglot (Rust + a `package.json` or `go.mod` app): also apply that
overlay. One `lefthook.yml`, one Justfile, both formatters.

## 2026 Rust defaults

| Job | Default | Honor instead when |
| --- | --- | --- |
| Compiler pin | `rust-toolchain.toml` `channel` = `rust-version` | mise `rust` already pins it — match, do not dual-pin different versions |
| Format | `cargo fmt` / rustfmt | `rustfmt.toml` already the style |
| Lint | `cargo clippy --all-targets` | clippy already in CI with extra `-D` — honor, do not stack rust-analyzer-only lints |
| Test | `cargo test` | `cargo nextest` already the suite |
| Lockfile | `--locked` when `Cargo.lock` is committed | library workspace that does not commit a lock |
| Audit | `cargo deny` / `cargo-audit` if already tooled | Do not add either on a throwaway |
| Commit-msg | Lefthook regex (`conventional-commits` / `tooling.md`) | — |
| Debug | `.vscode/launch.json` ([debug.md](debug.md)) | Honor existing named configs |

Do not add Node, husky, or commitlint. rustfmt + clippy come from the
toolchain `components`.

## `rust-toolchain.toml`

```toml
[toolchain]
channel = "1.99.0"   # exact: Cargo.toml rust-version
components = ["rustfmt", "clippy", "rust-analyzer"]
```

Pin a version, never `stable` as a moving channel in a team repo
unless the repo already standardized on `stable`. Honor an existing
file. If mise already has `rust`, set the same version — do not fight.

## mise

```toml
[tools]
lefthook = "VERSION"
just = "VERSION"
gitleaks = "VERSION"
typos = "VERSION"
# rust = "1.99.0"   # only if there is no rust-toolchain.toml
```

Prefer `rust-toolchain.toml` for rustc (Cargo reads it). mise for the
kit. Skip mise `rust` when the toolchain file exists.

## `.gitignore` extras

On top of `git-repo-setup` secrets/local-overrides, use
[github/gitignore Rust.gitignore](https://github.com/github/gitignore/blob/main/Rust.gitignore) plus:

```gitignore
target/
**/*.rs.bk
*.pdb
```

Commit `Cargo.lock` for binaries and apps. Libraries: honor whether
the lock is already committed. `target/` is never committed.

## Lefthook (Rust commands)

Keep gitleaks, typos, commit-msg, pre-push from `git-repo-setup`. Add:

```yaml
pre-commit:
  commands:
    fmt-rust:
      glob: "*.rs"
      run: cargo fmt -- {staged_files}
      stage_fixed: true
```

`cargo fmt` reads `edition` from `Cargo.toml`. rustfmt is the
pre-commit budget. clippy and tests belong in `just check` /
`just test`, not every commit.

## Recipes

```just
bootstrap:
    mise install
    cargo fetch
    lefthook install --force
    # if .env.example exists: cp -n .env.example .env

check:
    typos
    gitleaks dir --no-banner .
    cargo fmt --all -- --check
    cargo clippy --all-targets --locked

test:
    cargo test --locked

ci: check test
```

Drop `--locked` when the crate does not commit `Cargo.lock`. Honor
`clippy -- -D warnings` if that is already CI. Do not add `-D` as a
drive-by.

Workspace: `cargo fmt --all`, `cargo clippy --workspace --all-targets`,
`cargo test --workspace` (`rust-mono-repo`).

If `cargo deny` / `cargo-audit` is already tooled, add that command to
`check` (or `ci` if it is too slow for `check`).

Existing Makefile: add these **names**, keep Make.

## Debug

[debug.md](debug.md). Recommend CodeLLDB. `command -v rust-gdb` is
optional; CodeLLDB bundles lldb.

## Do not

- Add Node, husky, or commitlint to a Rust-only repo.
- Pre-commit `cargo test` / `cargo clippy` (that is `pre-push` / `ci`).
- A second formatter (`rustfmt` + dprint on `*.rs`).
- Pin `stable` in `rust-toolchain.toml` next to a `rust-version` and
  pretend they match.
- Dual-pin mise `rust` and `rust-toolchain.toml` at different
  versions.
- `clippy::all` deny-all as a drive-by on a crate that never had it.
- Omit `.vscode/launch.json` on a new Rust repo, or overwrite instead
  of merging.
