---
name: rust-gpui
description: >-
  Overlay on rust-idioms: pin GPUI, Application::run, Entity, Render,
  div. Use when generating, editing, or reviewing GPUI; when the user
  mentions gpui, Application::new, Entity, Render, cx.new, or Zed UI.
  Default is no on a greenfield tool — rust-egui unless they asked.
---

# GPUI 2026

Follow `rust-idioms`. This file fills the **GPUI** pin, `Application`,
`Entity`, and `Render`. Do not add GPUI to a 40-line CLI. Default is
**no** on a new tool — `rust-egui` unless the user asked for GPUI /
Zed-like UI. Do not invent a `gpui-app-structure` tree.

Sources: official GPUI docs (`gpui.rs`, `docs.rs/gpui`). Not a Zed
editor dump. Not AccessKit on **bare** GPUI. Widgets: `rust-gpui-kit`.
Webview: `rust-tauri`. Immediate-mode tools: `rust-egui`.

## First step

1. Read `Cargo.toml`. Pin is `gpui` (crates.io **or** a git dep on
   `zed-industries/zed`). Do not bump it. Do not switch crates.io ↔
   git as a drive-by. Do not write `version = "*"`. `gpui-kit` or
   `gpui-component` in the crate: widgets and `init` are
   `rust-gpui-kit`. Do not also pin `gpui` beside `gpui-kit`.
2. Honor the native UI already there (`gpui`, `egui`, `iced`, Relm4,
   Slint). Do not restyle them to GPUI as a drive-by.
3. No `gpui` and the user did not ask for GPUI / Zed-like: **stop**.
   New tool UI: `rust-egui`. New webview app: `rust-tauri`.
   New GPUI app that needs controls: `rust-gpui-kit`.

Official 0.2 docs: **macOS or Linux**, current stable Rust. Honor
Windows only if this pin already builds it.

## Pin

| Pin | Always use | Not yet |
| --- | --- | --- |
| crates.io 0.2.x | `Application::new().run`, `Render`, `cx.new`, `div` | GPUI 1.0 |
| git dep on Zed | that tree's `Application` / `Render` | switching to crates.io to "simplify" |

Pre-1.0. Breaking changes between versions are expected. Write the
form for **this** `Cargo.toml`. Do not copy a newer Zed API onto
crates.io 0.2.2.

## After every GPUI edit

```bash
cargo fmt -- <files>
cargo clippy -p <package>
cargo test -p <package>
```

Honor `gpui::test` / `TestAppContext` if the crate already uses
them. Do not add a second test harness.

## When it breaks

| Symptom | Usually means |
| --- | --- |
| APIs from a blog missing | crates.io 0.2 vs Zed git. Honor `Cargo.toml` |
| `version = "*"` in a PR | did not pin. Use the crate's version / git rev |
| Screen reader missing | GPUI has no AccessKit. Do not fake it |
| egui / iced + GPUI unasked | did not stop |
| Greenfield tool in GPUI unasked | default is `rust-egui` |

## What this skill owns

| Own | Leave |
| --- | --- |
| Pin, `Application::run`, `Entity`, `Render`, `div` | `rust-idioms` spelling |
| | Styled widgets, `gpui_kit::init` (`rust-gpui-kit`) |
| | Immediate-mode tools (`rust-egui`) |
| | Webview (`rust-tauri`) |
| | sqlx (`rust-backend`) |
| | Layout tree (`rust-idioms` `architecture.md`) |

## Hard rules

- Start with `Application::new().run`. Open a window in that
  callback. Root view: an `Entity` that implements `Render`.
- State that other views talk to is an **Entity** (`cx.new`). Do
  not stash a process `Mutex` as the app model.
- Draw with `div()` and the Tailwind-style chain (`flex`, `px`,
  `bg`). Custom `Element` only when `div` cannot say it.
- Do not block the GPUI executor (`std::thread::sleep`, sync fs on
  the UI path). Background: GPUI's executor / `App::spawn`. Honor
  Tokio if already a dep (`rust-tokio`) — do not nest runtimes.
- Domain modules must not import `gpui` types.
- Bare GPUI has no AccessKit. Do not fake it. Kit pin: AccessKit
  is `rust-gpui-kit` (it **overrides** this line).
- Do not restyle this into egui immediate-mode, or egui into
  `Render` trees.

## Default shapes

Official `gpui.rs` hello. Match names to **this** pin if they
drift.

```rust
use gpui::{
    div, prelude::*, px, rgb, size, App, Application, Bounds, Context,
    SharedString, Window, WindowBounds, WindowOptions,
};

struct HelloWorld {
    text: SharedString,
}

impl Render for HelloWorld {
    fn render(
        &mut self,
        _window: &mut Window,
        _cx: &mut Context<Self>,
    ) -> impl IntoElement {
        div()
            .flex()
            .bg(rgb(0x505050))
            .size(px(500.0))
            .justify_center()
            .items_center()
            .text_color(rgb(0xffffff))
            .child(format!("Hello, {}!", &self.text))
    }
}

fn main() {
    Application::new().run(|cx: &mut App| {
        let bounds = Bounds::centered(None, size(px(500.), px(500.0)), cx);
        cx.open_window(
            WindowOptions {
                window_bounds: Some(WindowBounds::Windowed(bounds)),
                ..Default::default()
            },
            |_, cx| {
                cx.new(|_| HelloWorld {
                    text: "World".into(),
                })
            },
        )
        .unwrap();
    });
}
```

## Do not add

| Need | Use | Do not add |
| --- | --- | --- |
| Zed-like UI | GPUI already there | egui / iced beside it |
| New tool UI | `rust-egui` | GPUI as fashion |
| Webview product | `rust-tauri` | GPUI under a WebView |
| Widget kit | `rust-gpui-kit` (`gpui-kit`); honor direct `gpui-component` | raw `gpui` + a second widget crate |
| Pin | the rev in `Cargo.toml` | `gpui = "*"` |

## LLM traps — never generate these

- `gpui = { version = "*" }`
- Switching crates.io 0.2 ↔ Zed git unasked
- `eframe::App` / `CentralPanel` in a GPUI crate
- AccessKit / screen-reader claims on **bare** GPUI (kit: `rust-gpui-kit`)
- `gpui` next to `gpui-kit` in `Cargo.toml`
- Adding GPUI next to egui / iced / Tauri unasked
- A `src/views/` hexagonal tree
- GPUI as the default for a greenfield debug tool
- Inventing a `rust-gpui-app-structure` tree

## Do not

- Restyle a working egui / iced / Tauri app into GPUI as a
  drive-by.
- Add GPUI to a new tool unless the user asked.
- Recopy `rust-egui`, `rust-tauri`, or `rust-gpui-kit` catalogs here.
- Teach a Zed editor encyclopedia.
