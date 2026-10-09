---
name: sveltekit-app-structure
description: >-
  Structures SvelteKit apps: official src/routes and src/lib tree,
  server-only modules, colocate route-only widgets, #lib on Kit 3 /
  $lib on Kit 2. Use when scaffolding a SvelteKit app, adding a route,
  choosing src/lib vs colocation, or the user mentions svelte.config,
  vite.config, src/routes, #lib, $lib, or SvelteKit app structure.
  Coding stays in svelte and the Svelte plugin.
---

# SvelteKit App Structure

Layout and route boundaries for SvelteKit. Coding idioms live in `svelte`
and the Svelte plugin. Types follow `typescript-idioms` except **layout**:
do not flatten `src/routes` into `src/<noun>/`.

Sources: official `kit/project-structure`, `kit/routing`,
`kit/creating-a-project`, `kit/server-only-modules`,
`kit/migrating-to-sveltekit-3`. Not the plugin runes catalog. New
app: `npx sv create` (Kit 3). Not their extra add-ons unless asked.
Unit tests: `typescript-unit-tests`. Journeys: `e2e-tests`.

## First step

1. Read `package.json` (`@sveltejs/kit`) and the app config: Kit 3
   `vite.config.*`; Kit 2 `svelte.config.*`.
2. Find `src/routes`. Match that shape (`.ts` vs `.js`). Honor `$lib`
   on 2.x and `#lib` on 3.x.
3. Never edit `.svelte-kit/` (generated).

No `@sveltejs/kit`: Vite + Svelte only. Honor it. Do not add Kit as a
drive-by.

`encore.app` in the same workspace: Encore owns HTTP APIs. This tree is
the UI. Call `encore gen client`. Do not put `//encore:api` here. No
combined skill yet. `tauri.conf.json` / `src-tauri/`: this tree is
still the UI. Shell: `rust-tauri` / `rust-tauri-app-structure`. Do
not put `+page.svelte` under `src-tauri/`. Several `package.json` /
`pnpm-workspace.yaml`: `typescript-mono-repo`. This file stays the
Kit app.

## Hard rules

- **One app config.** Kit 3: `sveltekit()` in `vite.config`. Kit 2:
  `svelte.config`. A leftover `svelte.config` on Kit 3 is migration
  debt — do not add one. A second config is a second app.
- **Routes are `src/routes` + `+` files.** URL path = directory.
  `+page.svelte` is a page. `+layout.svelte` wraps children with
  `{@render children()}`. `+page.server.ts` is server `load` / actions.
- **Shared UI lives in `src/lib`.** Import `#lib` on Kit 3 (`package.json`
  `"imports"`), `$lib` on Kit 2. Route-only widgets colocate in that
  route. Do not invent `src/components/` as a second shared tree. Do
  not rewrite `$lib` on a 2.x pin.
- **Secrets are server-only.** `src/lib/server` or `*.server.ts`. Do
  not import them from `+page.svelte` or other client modules.
- **New Kit app is `npx sv create`.** Do not invent `src/pages/` or
  `src/app/` routers.
- Data: `load` in `+page.server.ts` / `+page.ts`. Remote functions only
  when `svelte` says the flag is already on.

## Choose a layout

| Situation | Layout |
| --- | --- |
| New Kit app | Official `sv create` tree |
| Vite + Svelte, no Kit | Honor Vite. Do not add Kit |
| Widget used by one route | Colocate in that route directory |
| Widget or helper used by several routes | `src/lib` (`#lib` / `$lib` per pin) |
| Secrets, DB, private env | `src/lib/server` or `*.server.ts` |
| Param matcher | Kit 3 `src/params.js`; Kit 2 `src/params/` |
| Static unhashed file (`robots.txt`) | `static/` |
| Encore API + this UI | Kit consumes the Encore client. No duplicate API routes |

Start as the official tree. Do not invent feature / domain / usecase
folders on a greenfield Kit app.

## Small app (official)

```
my-app/
  src/
    lib/
      server/            # never imported by the client
    routes/
      +layout.svelte
      +page.svelte
      +page.server.ts    # honor .js if the repo is JS
      about/
        +page.svelte
    app.html
    hooks.server.ts      # optional
    params.ts            # Kit 3 matchers; Kit 2 uses src/params/
  static/
  tests/                 # Playwright if the repo already has it (`e2e-tests`)
  package.json           # Kit 3: "imports": { "#lib": …, "#lib/*": … }
  tsconfig.json          # Kit 3 extends $app/tsconfig; Kit 2 .svelte-kit/tsconfig.json
  vite.config.ts         # Kit 3: sveltekit({ … }). Kit 2 also has svelte.config.*
```

Unit tests colocate (`foo.test.ts`) when Vitest is in the repo
(`typescript-unit-tests`).

## Shared code

| Need | Put it |
| --- | --- |
| Helper used by one route | Next to that `+page.svelte` |
| Helper used by several routes | `src/lib/<noun>` (`#lib` / `$lib`) |
| Server secret / DB client | `src/lib/server` or `*.server.ts` |
| Route data | `load` in `+page.server.ts` / `+layout.server.ts` |
| HTML form POST | Form actions in `+page.server.ts` |
| Webhook / non-HTML API | `+server.ts` |

No `util/`, `common/`, `helpers/`, `components/` at `src/` root. No
`domain/` / `usecase/` / `adapter/` trees unless the repo already has
them.

## Do not add

| Need | Use | Do not add |
| --- | --- | --- |
| Pages / URLs | `src/routes` + `+` files | `src/pages/`, React Router, a hand-rolled router |
| Shared modules | `src/lib` (`#lib` on 3, `$lib` on 2) | `src/components/` beside `src/lib` |
| Server secrets | `src/lib/server`, `*.server.ts` | Importing them from `+page.svelte` |
| New app | `npx sv create` | `npm create vite` then invent Kit files |
| Backend HTTP in this repo | Encore client, or Kit `load` / actions | A second Express/Hono next to Kit |
| Generated types | `./$types`, `PageProps` | Hand-copied `PageData` on Kit 2.16+ |

## Growth

1. One `+page.svelte` at `src/routes`.
2. Server data or actions → `+page.server.ts` next to it.
3. Second route needs the widget → `src/lib`.
4. Secrets appear → `src/lib/server`.
5. Split a route only for a real URL boundary. Shared layout stays a
   `+layout.svelte`.

## After layout changes

```bash
npx tsc --noEmit -p <tsconfig>   # or the typecheck / svelte-check script
```

Validate new `.svelte` files with the plugin autofixer (`svelte`).

## LLM traps — never generate these

- `src/pages/` or `src/app/` like Next
- Importing `src/lib/server` from `+page.svelte`
- A second app config or a second `src/routes`
- Feature / domain / usecase folder trees on a greenfield Kit app
- `#lib` / `$app/manifest` / config-only-in-Vite on a 2.x pin
- `$lib` or a new `svelte.config.js` on a 3.x pin
- `+server.ts` as the default for a browser `<form>`
- Restyling colocated route files into `src/lib` as a drive-by
- Applying `typescript-idioms` `src/index.ts` + `src/<noun>/` to Kit

## Do not

- Restyle a working `sv create` tree as a drive-by.
- Add SvelteKit to a Vite SPA unless asked.
- Recite runes or the pin table (those stay in `svelte`).
- Edit `.svelte-kit/` or commit it.
