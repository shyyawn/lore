---
name: rust-egui
description: >-
  Overlay on rust-idioms: pin egui and eframe, immediate-mode App::ui,
  run_native, AccessKit, wgpu default. Use when generating, editing, or
  reviewing egui or eframe; when the user mentions egui, eframe,
  CentralPanel, run_native, or immediate-mode GUI.
---

# egui 2026

Follow `rust-idioms`. This file fills the **egui** pin and
immediate-mode app loop. Do not add egui to a 40-line CLI. Do
not invent an `egui-app-structure` tree — layout stays
`rust-idioms`.

Sources: official egui / eframe docs (`docs.rs/eframe`,
`github.com/emilk/egui`). Not an egui-plot dump. Webview desktop:
`rust-tauri`. Zed-like retained UI: `rust-gpui`. Tests:
`rust-unit-tests`.

## First step

1. Read `Cargo.toml`. Pin is `egui` / `eframe`. Do not bump it. Do
   not pin `winit` / `wgpu` yourself next to it unless the crate
   already does.
2. Honor the native UI already there (`egui`, `iced`, Relm4, Slint,
   GPUI, Dioxus). Do not restyle them to egui as a drive-by.
3. No GUI crate and the task is not a native UI: **stop**.
   `rust-idioms`. New all-Rust tool UI with none: **eframe**.
   Webview app: `rust-tauri`. User asked for GPUI / Zed-like:
   `rust-gpui`.

## Pin

| Pin | Always use | Not yet |
| --- | --- | --- |
| 0.36 | `App::ui`, wgpu default, AccessKit default | 0.37 |
| 0.35 | `App::ui` (`update` deprecated), wgpu default | bumping to 0.36 to unlock a line |
| 0.32–0.34 | honor `App::update` | bumping to unlock `App::ui` |
| below 0.32 | that minor | 0.35-only APIs |

`App::ui` landed in **0.35**. Write the modern form for **that**
pin. Do not emit `App::update` on 0.35+. Do not emit `App::ui` on a
pin that still has only `update`.

`run_ui_native` is fine for a native-only app with no persistence.
Persistence: `run_native` + the `persistence` feature if already on.

## After every egui edit

```bash
cargo fmt -- <files>
cargo clippy -p <package>
cargo test -p <package>
```

Honor `#[cfg(target_arch = "wasm32")]` if the crate already ships
web. Do not add wasm as a drive-by.

## When it breaks

| Symptom | Usually means |
| --- | --- |
| `update` missing on 0.35+ | the trait method is `ui` |
| `ui` missing below 0.35 | that pin is still `update` |
| No screen reader on native | AccessKit feature off. Default is on — do not disable it |
| Huge native binary | glow vs wgpu. Honor the renderer already in `NativeOptions` |
| iced / GPUI + egui unasked | did not stop |

## What this skill owns

| Own | Leave |
| --- | --- |
| Pin, `eframe::App`, `run_native` / `run_ui_native`, immediate-mode `ui`, AccessKit on | `rust-idioms` spelling |
| | Webview shell (`rust-tauri`) |
| | GPUI entities / `Render` (`rust-gpui`) |
| | sqlx (`rust-backend`) |
| | Layout tree (`rust-idioms` `architecture.md`) |

## Hard rules

- Implement `eframe::App`. Draw in `ui` (0.35+) every frame. App
  state lives on `self`. Do not rebuild a retained widget tree as
  if this were iced.
- Start with `eframe::run_native` (or `run_ui_native` when
  persistence is not needed). `NativeOptions::default()` unless the
  crate already sets a viewport.
- AccessKit stays **on** (eframe default). Do not disable it to
  shrink a binary.
- wgpu is the 0.35+ default renderer. Honor `glow` if already
  selected. Do not enable both as fashion.
- Do not block the UI thread (`std::thread::sleep`, sync fs, a
  long `reqwest::blocking`). I/O: a channel / `std::thread`, or
  Tokio if the crate already has it (`rust-tokio`).
- Domain modules must not import `egui` / `eframe` types.
- `#![windows_subsystem = "windows"]` in release is fine. Do not
  copy `eframe_template` extras unasked.

## Default shapes

0.35+. Honor `update` below 0.35.

```rust
use eframe::egui;

fn main() -> eframe::Result {
    let options = eframe::NativeOptions::default();
    eframe::run_native(
        "My egui App",
        options,
        Box::new(|_cc| Ok(Box::new(MyApp::default()))),
    )
}

#[derive(Default)]
struct MyApp {}

impl eframe::App for MyApp {
    fn ui(&mut self, ui: &mut egui::Ui, _frame: &mut eframe::Frame) {
        egui::CentralPanel::default().show(ui, |ui| {
            ui.heading("hello");
        });
    }
}
```

## Do not add

| Need | Use | Do not add |
| --- | --- | --- |
| Native tool UI | eframe already there | iced / Slint / GPUI beside it |
| New tool UI | this pin | Tauri as fashion; Xilem as default |
| Webview product | `rust-tauri` | egui inside a WebView |
| Zed-like retained UI | `rust-gpui` if asked / already | restyle GPUI to egui |
| Extra widgets | honor `egui_extras` | add it as fashion |

## LLM traps — never generate these

- `App::update` on a 0.35+ pin (`App::ui`)
- `App::ui` on a pin below 0.35 that still has `update`
- Disabling AccessKit to "simplify"
- `egui::Context` in a domain module
- Adding egui next to iced / Relm4 / Slint / GPUI
- `eframe_template` wasm glue on a native-only crate
- Bumping 0.34 → 0.35 to unlock `App::ui`
- Inventing `src/views/` / `widgets/` hexagonal trees

## Do not

- Restyle a working iced / Relm4 / Slint / GPUI app into egui as a
  drive-by.
- Invent a `rust-egui-app-structure` tree. Honor `rust-idioms`.
- Recopy `rust-tauri`, `rust-gpui`, or `rust-gpui-kit` catalogs here.
- Teach an egui-plot / emath encyclopedia.
