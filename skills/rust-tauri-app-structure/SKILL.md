---
name: rust-tauri-app-structure
description: >-
  Structures Tauri 2 apps: official src-tauri plus web src/,
  capabilities/, lib.rs run and thin main.rs. Use when scaffolding a
  Tauri app, adding a command module, choosing src-tauri vs frontend,
  or the user mentions tauri.conf.json, src-tauri, capabilities, or
  Tauri app structure. Coding stays in rust-tauri.
---

# Tauri App Structure

Layout and process boundaries for Tauri 2. Coding idioms live in
`rust-tauri`. Frontend layout stays `sveltekit-app-structure` /
`typescript-idioms`. Language stays `rust-idioms` except **layout**:
do not flatten `src-tauri/` into repo-root `src/main.rs`.

Sources: official `v2.tauri.app/start/project-structure`,
`start/create-project`, `security/capabilities`. New app:
`create-tauri-app`. Not their extra templates unless asked.

## First step

1. Read `src-tauri/tauri.conf.json` and `src-tauri/Cargo.toml`.
2. Find `src-tauri/src/lib.rs` and `capabilities/`. Match that shape.
3. Never edit `src-tauri/target/` or generated `gen/schemas` as
   source.

No `tauri.conf.json`: this file does not apply. New webview desktop:
`create-tauri-app`, then `rust-tauri`. All-Rust UI: `rust-egui` /
`rust-gpui`. Do not add `src-tauri/` as a drive-by.

SvelteKit in the same repo: this tree is the **shell**. Kit stays
`src/routes`. Do not put `+page.svelte` under `src-tauri/`. Several
`package.json`: `typescript-mono-repo`. Several `Cargo.toml`:
`rust-mono-repo`. This file stays the Tauri app.

## Hard rules

- **Two trees.** Web UI at the repo root (`src/`, `package.json`).
  Rust host in `src-tauri/` (`Cargo.toml`, `tauri.conf.json`,
  `capabilities/`). Do not merge them.
- **`lib.rs` holds `run`.** `main.rs` calls `app_lib::run()` and
  stays tiny. Mobile uses the library entry. Do not put commands
  only in `main.rs`.
- **Capabilities live in `src-tauri/capabilities/`.** JSON or TOML.
  Window labels. Do not inline a growing permission list into
  `tauri.conf.json` as the default.
- **Commit `src-tauri/Cargo.lock`.** Do not commit `src-tauri/target`.
- **New app is `create-tauri-app`.** Do not invent an Electron
  `electron/` tree, or a Kit `src/routes` inside `src-tauri/`.

## Choose a layout

| Situation | Layout |
| --- | --- |
| New webview desktop | Official `create-tauri-app` tree |
| Existing web app, add a shell | `tauri init` → `src-tauri/` beside the web `src/` |
| SvelteKit UI | Kit tree unchanged; `devUrl` / `frontendDist` point at it |
| Rust-only Tauri (no JS) | `src-tauri/` as the project root, or a workspace member |
| Commands grouped | `src-tauri/src/commands.rs` (`pub`). `lib.rs` registers |
| Secrets / fs scopes | capability files, not frontend env |

Start as the official tree. Do not invent `domain/` / `adapter/`
inside `src-tauri/` on a greenfield app.

## Small app (official)

```
tauri-app/
  package.json
  index.html
  src/                     # web UI (Svelte: sveltekit-app-structure)
  src-tauri/
    Cargo.toml
    Cargo.lock
    build.rs
    tauri.conf.json
    capabilities/
      default.json
    src/
      main.rs              # app_lib::run() only
      lib.rs               # run + generate_handler!
    icons/
```

## Shared code

| Need | Put it |
| --- | --- |
| Command used by the webview | `src-tauri/src/lib.rs` or `commands.rs` |
| Domain rules | a noun module with **no** `tauri` types |
| Frontend page / component | web `src/` (`sveltekit-app-structure`) |
| Permission | `src-tauri/capabilities/<name>.json` |
| Bundle / window chrome | `tauri.conf.json` |

No `util/` / `common/` / `helpers/` at `src-tauri/src/` root.

## Do not add

| Need | Use | Do not add |
| --- | --- | --- |
| Pages | web `src/` / Kit `src/routes` | `src-tauri/src/routes/` |
| IPC | `#[tauri::command]` (`rust-tauri`) | a local axum server as the UI bridge |
| New app | `create-tauri-app` | Electron + a hand-rolled `src-tauri/` |
| Permissions | `capabilities/` | a second allowlist file on 2.x |
| Native UI | `rust-egui` / `rust-gpui` | egui inside the WebView as fashion |

## Growth

1. `create-tauri-app` / `tauri init`. One command in `lib.rs`.
2. Second command group → `commands.rs`.
3. Domain rules that need tests → noun module, no `tauri` types.
4. Split a workspace only when `rust-mono-repo` earns it.
5. Frontend growth stays the frontend skill.

## After layout changes

```bash
cargo fmt --all
cargo clippy -p <package>
cargo test -p <package>
```

Frontend typecheck stays the frontend skill.

## LLM traps — never generate these

- Repo-root `src/main.rs` as the Tauri host (that is `src-tauri/`)
- Kit `src/routes` or Next `app/` inside `src-tauri/`
- Commands only in `main.rs` on a 2.x mobile-ready template
- `allowlist` on Tauri 2
- Hexagonal `domain/` / `adapter/` on a greenfield `src-tauri/`
- Applying `rust-idioms` `src/main.rs` next to `Cargo.toml` at the
  Git root of a Tauri+web app
- Adding `src-tauri/` to an egui / GPUI crate unasked

## Do not

- Restyle a working `create-tauri-app` tree as a drive-by.
- Add Tauri to an egui / GPUI / iced app unless asked.
- Recite commands, capabilities catalogs, or the pin table (those
  stay in `rust-tauri`).
- Commit `src-tauri/target/` or restyle the web tree into Rust.
