---
name: rust-tauri
description: >-
  Overlay on rust-idioms: pin Tauri 2, capabilities, #[tauri::command],
  invoke, no UI-thread block, dual Cargo+npm plugins. Use when
  generating, editing, or reviewing Tauri; when the user mentions
  tauri, src-tauri, tauri.conf.json, invoke, capabilities, or
  #[tauri::command]. Layout: rust-tauri-app-structure.
---

# Tauri 2026

Follow `rust-idioms`. This file fills the **Tauri** pin, commands,
and capabilities. Do not add Tauri to a 40-line CLI. Do not fork
third-party `tauri-skills` packs into `skills/`.

Sources: official Tauri 2 docs (`v2.tauri.app`). Not a plugin dump.
Not Electron wars. Layout: `rust-tauri-app-structure`. Frontend:
`svelte` / `typescript-idioms` (honor React / Vue if already there).
Runtime on commands: `rust-tokio`. Persistence: `rust-backend`.

## First step

1. Read `src-tauri/Cargo.toml` and `src-tauri/tauri.conf.json`. Pin
   is `tauri`. Do not bump it. Do not emit Tauri **3** alpha.
2. Honor the shell already there (Tauri, Dioxus desktop, Electron).
   Do not restyle Electron / Dioxus to Tauri as a drive-by.
3. No webview shell and the task is not a desktop app: **stop**.
   `rust-idioms`. New webview desktop with none: **Tauri 2**.
   All-Rust UI: `rust-egui` / `rust-gpui`. Not this file.

Kit: `git-repo-setup-rust` **and** `git-repo-setup-typescript` when
the frontend is JS/TS. One Lefthook, one Justfile.

## Pin

| Pin | Always use | Not yet |
| --- | --- | --- |
| 2.12+ | capabilities, `#[tauri::command]`, `invoke` from `@tauri-apps/api/core`, `lib.rs` `run` | Tauri 3 |
| 2.0–2.11 | same capabilities model; that minor's MSRV | bumping to 2.12 to unlock a line |
| 1.x | honor allowlist | capabilities as if it were 2 |

Tauri 2.12 MSRV is **1.90**. A crate `rust-version` below that stays
on an earlier 2.x. Do not bump `rust-version` or `tauri` to unlock
an API. Write the modern form for **that** pin.

## After every Tauri edit

```bash
cargo fmt -- <files>
cargo clippy -p <package>
cargo test -p <package>
```

Frontend typecheck stays the frontend skill. Journeys: `e2e-tests`.

## When it breaks

| Symptom | Usually means |
| --- | --- |
| `invoke` denied / command missing | not in `generate_handler!`, or capabilities do not grant it |
| UI freeze on a command | sync command did I/O on the main thread. `async fn` |
| `pub fn` command in `lib.rs` fails glue | commands in `lib.rs` are not `pub`. Modules: `pub` |
| Plugin API missing in JS | added the crate, not the npm package (or the reverse) |
| Tauri 3 types on a 2.x pin | did not honor the pin |
| Electron + Tauri in one app unasked | did not stop |

## What this skill owns

| Own | Leave |
| --- | --- |
| Pin, `#[tauri::command]`, `invoke`, capabilities, plugin dual-install, no UI-thread block | `rust-idioms` spelling |
| | `src-tauri/` tree (`rust-tauri-app-structure`) |
| | Svelte / Kit / TS (`svelte`, `sveltekit-app-structure`, `typescript-idioms`) |
| | sqlx / Diesel (`rust-backend`) |
| | Native Rust UI (`rust-egui`, `rust-gpui`) |

## Hard rules

- Command: parse at the edge → **one** call → `Result`. No business
  rules in the command. No `unwrap` on user input. 4xx vs 5xx:
  `api-contracts` for HTTP you own; command errors stay typed.
- Commands in `lib.rs` are **not** `pub`. In a module they **are**
  `pub`. Names are unique across modules. Register with
  `generate_handler!`.
- I/O commands are `async fn`. A sync command that blocks the
  WebView thread is a bug.
- Frontend calls `invoke` from `@tauri-apps/api/core`. Do not use
  Tauri 1 `@tauri-apps/api/tauri` on a 2.x pin.
- Capabilities in `src-tauri/capabilities/`. Deny by default beyond
  what the window needs. Do not grant `fs:default` for one read.
  Window **labels**, not titles.
- Plugins: Cargo crate **and** npm package, then a capability.
  Honor the plugin already there. Do not add `shell` / `fs` as
  fashion.
- Domain modules must not import `tauri` types. Identity is an
  argument.

## Default shapes

```rust
#[tauri::command]
fn greet(name: String) -> String {
    format!("hello, {name}")
}

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![greet])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

```ts
import { invoke } from '@tauri-apps/api/core';
const msg = await invoke('greet', { name });
```

`main.rs` stays a one-line `app_lib::run()`. Tree:
`rust-tauri-app-structure`.

## Do not add

| Need | Use | Do not add |
| --- | --- | --- |
| Webview desktop | Tauri already there | Electron / Neutralino beside it |
| New webview app | this pin | Tauri 3 alpha; a second shell |
| All-Rust UI | `rust-egui` / `rust-gpui` | Tauri as fashion on a tool |
| Frontend | honor Svelte / React / Vue | a second UI framework |
| Extra plugin | honor the crate | `fs` / `shell` unasked |

## LLM traps — never generate these

- Tauri 3 APIs on a 2.x pin
- Tauri 1 allowlist / `@tauri-apps/api/tauri` on 2.x
- `pub fn` `#[tauri::command]` in `lib.rs`
- Sync command that hits disk / net
- Adding the Cargo plugin and skipping npm (or the reverse)
- `fs:default` for one path
- Restyling Electron / Dioxus / egui / GPUI to Tauri as a drive-by
- Bumping Tauri 2.11 → 2.12 to unlock a line
- Inventing `src/routes/` inside `src-tauri/`

## Do not

- Restyle a working Electron / Dioxus desktop app into Tauri as a
  drive-by.
- Recopy `rust-tauri-app-structure` trees here.
- Recopy `svelte` runes or `rust-backend` sqlx here.
- Teach a Tauri plugin encyclopedia.
- Fork `full-stack-skills/tauri-skills` into `skills/`.
