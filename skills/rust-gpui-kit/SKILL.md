---
name: rust-gpui-kit
description: >-
  Overlay on rust-gpui: pin gpui-kit, init, styled gpui-component
  widgets, one dep (do not also pin gpui). Use when generating,
  editing, or reviewing gpui-kit or gpui-component; when the user
  mentions gpui-kit, gpui-component, gpui_kit::init, Button, Root, or
  GPUI Kit.
---

# GPUI Kit 2026

Follow `rust-gpui`. This file fills the **gpui-kit** pin, `init`, and
styled widgets. Do not add the kit to a 40-line CLI. Do not list
`gpui` next to `gpui-kit`.

Sources: official GPUI Kit (`gpui-kit.com`, docs.rs `gpui-kit`). Not
a 75-widget dump. Not `gpui-shell`. Core GPUI: `rust-gpui`. Tests:
`rust-unit-tests`.

## First step

1. Read `Cargo.toml`. Pin is `gpui-kit`, or a direct `gpui-component`
   (older apps). Do not bump it. Do not add `gpui` / `gpui-pre`
   beside `gpui-kit`.
2. Honor the widget crate already there (`gpui-kit`,
   `gpui-component`, or none). Do not restyle a `div`-only GPUI app
   into the kit as a drive-by.
3. No kit / component and the task is not widgets: **stop**.
   `rust-gpui`. New GPUI app that needs controls: **gpui-kit**.

Bare `gpui` with no kit: `rust-gpui`. This file does not apply.

## Pin

| Pin | Always use | Not yet |
| --- | --- | --- |
| `gpui-kit` 0.7 | `gpui_kit::*`, `application()`, `init`, `open_window`, `component::` | 0.8 |
| `gpui-component` 0.5–0.6 as a direct dep | `gpui_component::init`; honor git `gpui` if that is the pin | restyle to `gpui-kit` as a drive-by |
| git `longbridge/gpui-component` | that tree | switching to crates.io 0.7 unasked |

`gpui-kit` pins GPUI for you (`gpui-pre` 0.3.8 on 0.7.1). Do not
also pin `zed-industries/zed` git. Write the form for **this**
`Cargo.toml`. Kit 0.7 ships **macOS, Windows, Linux** (and WASM if
the crate already targets it). This **overrides** `rust-gpui` 0.2
macOS/Linux-only.

## After every kit edit

```bash
cargo fmt -- <files>
cargo clippy -p <package>
cargo test -p <package>
```

Honor `#[gpui_kit::test]` / `test-support` if already a
dev-dependency. Do not add it as fashion.

## When it breaks

| Symptom | Usually means |
| --- | --- |
| Theme / Button looks unstyled | skipped `gpui_kit::init(cx)` (first line of `run`) |
| Duplicate GPUI types | listed `gpui` next to `gpui-kit` |
| `Application::new` missing | kit apps use `gpui_kit::application()` |
| Nested `Root` / `Root` from the builder | `open_window` already wraps `Root`. Return the view |
| Overlays missing on `cx.open_window` | wrap `Root::new` yourself, or use `open_window` |
| `gpui-shell` JS in a Rust-only app | did not stop. Do not add shell |

## What this skill owns

| Own | Leave |
| --- | --- |
| Pin, `gpui_kit::init`, `application()`, styled `gpui-component` widgets, no second `gpui` pin | `rust-gpui` `Entity` / `Render` / `div` |
| AccessKit through the kit layer (overrides bare GPUI) | `gpui-shell` / JS extensions |
| | sqlx (`rust-backend`); egui (`rust-egui`); Tauri (`rust-tauri`) |

## Hard rules

- One dep: `gpui-kit`. `use gpui_kit::*;` **is** GPUI. Do not add
  `gpui =` next to it.
- Call `gpui_kit::init(cx)` first inside `run`. Theme and globals
  depend on it. Direct `gpui-component`: `gpui_component::init(cx)`.
- Start with `gpui_kit::application()` (not `Application::new` on
  a kit pin). `open_window` after init. `open_window` wraps
  `Root`. The builder returns the content view — do not wrap
  `Root::new` again. Honor a crate that still uses `cx.open_window`
  + `Root::new` (0.6 / getting-started).
- Styled controls: `gpui_kit::component` (`Button`, …). Do not
  restyle them into raw `div` as a drive-by. Own design system:
  honor `gpui-base` if already the layer — do not mix both as
  fashion.
- AccessKit is in the kit layer. Do not disable it. This
  **overrides** `rust-gpui` "GPUI has no AccessKit" when the kit
  is the pin.
- Domain modules must not import `gpui_kit` / `gpui_component`
  types.

## Default shapes

0.7 crate README. `open_window` wraps `Root`. Honor
`cx.open_window` + `Root::new` if that is already the crate.

```toml
gpui-kit = "0.7"
```

```rust
use gpui_kit::component::button::*;
use gpui_kit::*;

struct Hello;

impl Render for Hello {
    fn render(
        &mut self,
        _: &mut Window,
        _: &mut Context<Self>,
    ) -> impl IntoElement {
        div().child(Button::new("ok").primary().label("Let's Go!"))
    }
}

fn main() {
    gpui_kit::application().run(|cx| {
        gpui_kit::init(cx);
        gpui_kit::open_window(WindowOptions::default(), cx, |_, cx| {
            cx.new(|_| Hello)
        })
        .expect("failed to open window");
    });
}
```

Do not write `0.7.1` to unlock a line. Honor the minor in
`Cargo.toml`. `VERSION` never `latest`.

## Do not add

| Need | Use | Do not add |
| --- | --- | --- |
| GPUI + widgets | `gpui-kit` already there | a second `gpui` pin |
| New GPUI app with controls | this pin | raw `gpui` + hand-rolled buttons |
| Direct `gpui-component` 0.5–0.6 | honor it | restyle to `gpui-kit` unasked |
| Own design system | honor `gpui-base` | `gpui-component` beside it as fashion |
| JS extensions | honor `gpui-shell` | add shell unasked |
| Icons | honor `gpui-kit-assets` / default `assets` | a second icon crate |

## LLM traps — never generate these

- `gpui` and `gpui-kit` in the same `Cargo.toml` unasked
- `gpui = "*"` or Zed git next to `gpui-kit` 0.7
- Skipping `init(cx)`
- `Root::new` inside `gpui_kit::open_window` (it already wraps)
- Skipping `Root` on `cx.open_window`
- `Application::new` on a kit pin
- A 75-widget encyclopedia / every `tree-sitter-*` feature
- Restyling `gpui-component` 0.5 into `gpui-kit` as a drive-by
- `gpui-shell` on a Rust-only app
- Inventing `src/views/` / `components/` hexagonal trees

## Do not

- Restyle a working `div`-only GPUI crate into the kit as a
  drive-by.
- Recopy `rust-gpui` `Entity` / `Render` catalogs here.
- Teach a `gpui-component` widget encyclopedia.
- Fork Longbridge docs into `skills/`.
