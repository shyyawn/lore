# Family, names, sources

How lore skills relate, what to call a new one, and how they were
researched. Shape: [SKILL.md](SKILL.md). Look: [voice.md](voice.md).
Kinds: [kinds.md](kinds.md).

## Final form

Write the **final form** the first time. Same rule as `go-idioms`: do
not emit `go-2026` and wait for a rename.

The Aug 17–19 path (dated name → troubleshooting → split layout →
hub/overlay → catalog overlays → tighten) is **paid-for pressure**.
Do not replay it as a lifecycle. Apply the pressure **while authoring**.

| Pressure (do this now) | Not (we already did this) |
| --- | --- |
| Durable name (`go-idioms`). Title may say 2026 | Directory `go-2026` / `encore-go-2026` |
| Coding skill + app-structure when layout fights coding | One mega file that scaffolds *and* restyles |
| Combined skill when two platforms meet | Stuff Temporal into `encore-go` |
| Overlay / don't fork vendor | Copy a plugin or `conventional-commit-message` into `skills/` |
| Table / template / one-line rule | Essay SKILL.md, "tighten later" |
| Sibling when one topic is ~80 lines | Blob SKILL.md, "split later" |
| Child names the override; parent points back | Silent contradiction; copied catalogs |
| Overlay drops rows the parent already solved | Language-fixed mistakes restated |
| Debug JSON in overlay `debug.md` | Recite JSON in SKILL.md |
| Hub + language overlay; one Lefthook, one Justfile | A kit per language, stacked hook runners |
| `When it breaks` for traps the agent will hit | No troubleshooting until the first incident |
| Earn / default **no** for an expensive next stage | Always-on DDD / always-on second `go.mod` |

How to land on that form in **one pass**:

1. Research ([Sources](#sources-research)). Inventory. Honor existing.
2. Durable name. Kind ([kinds.md](kinds.md)). New domain → hub or
   playbook, not a hang-off `go-idioms`.
3. Spine in [voice.md](voice.md). Lead, First step, table or Hard rules,
   Do not. Catalogs in siblings from the first write.
4. Two jobs or ~80 lines for one topic → split **in this pass**.
5. Parent pointer + README row + `make install`.

Tighten is for a **change** to a skill that already drifted. It is not
a planned phase of a new skill.

## New domain

The overlay table below is this repo's **current** stack. A skill that
is not Go, TypeScript, Python, Rust, CSS, Encore, Temporal, Svelte,
Django, FastAPI, NestJS, or career copy does **not** hang under
`go-idioms`. It is a hub, a lone playbook, or the start of a new
family. Career copy hangs under `customize-cv`.

| Situation | Do |
| --- | --- |
| Same job, narrower fill | Overlay. Child names the override. Parent points back. |
| New job, no parent | Lone playbook. Stub + [voice.md](voice.md). |
| New job that will grow overlays | Hub **now** (`git-repo-setup` shape). A later overlay is a **new** skill when that facet exists — not a phase of the hub |
| Two jobs that meet | Combined skill (`encore-temporal-go-app-structure` shape). |
| Already owned in the tree | **Stop.** Follow that skill. |

Example: `requirement-to-architecture-to-design` is a workflow playbook.
It is not an overlay on `encore-go`. A later
`requirement-to-architecture-to-design-encore` would overlay it.

## Overlay family (current stack)

Do not invent a parallel `go-idioms`, a second `rust-idioms`, a second
`encore-go`, a second `svelte`, a second `django` / `fastapi` /
`nestjs`, or a second `customize-cv`. Find the cell. Add a child.
Point both ways.

| Skill | Kind | Parent | Overrides / fills |
| --- | --- | --- | --- |
| `new-change-lore-skills` | authoring | Cursor `create-skill` | House voice. Not a fork of create-skill. |
| `conventional-commits` | vendor overlay | `conventional-commit-message` (install, don't copy) | Go/Python/TS/Rust scopes, HEREDOC, no Node on Go/Python/Rust |
| `git-repo-setup` | hub | — | Kit: init, Lefthook, mise, just/Make, ignore, debugger policy |
| `git-repo-setup-go` | language overlay | `git-repo-setup` | Go commands + Delve JSON |
| `git-repo-setup-typescript` | language overlay | `git-repo-setup` | Biome/tsc/vitest + Node / Next / SvelteKit / Expo JSON |
| `git-repo-setup-python` | language overlay | `git-repo-setup` | uv/ruff/pytest + debugpy JSON |
| `git-repo-setup-rust` | language overlay | `git-repo-setup` | rustfmt/clippy/cargo test + CodeLLDB JSON |
| `create-readme-and-other-markdown-documentation` | workflow / playbook | — | README and other Markdown. Kit still owns bootstrap existence |
| `source-of-truth` | workflow / playbook | — | One writer per fact. GET hits one store. |
| `data-modeling` | workflow / playbook | — | Logical schema. JSONB is a sealed snapshot. |
| `identity` | workflow / playbook | — | Natural entity → business key. UUID extra. |
| `api-contracts` | workflow / playbook | — | 4xx domain vs 5xx crash. Additive wire. |
| `evolve-safely` | workflow / playbook | — | Expand/contract. Roll forward and back. |
| `authz-boundaries` | workflow / playbook | — | Actor and tenant. Tenant in the query. |
| `choose-collections` | workflow / playbook | — | In-memory chooser. Invent default no. |
| `requirement-to-architecture-to-design` | workflow / playbook | — | Requirements then architecture then design. |
| `review-change` | workflow / playbook | — | Tick catalogs 1–7 plus the language pin. |
| `customize-cv` | workflow / playbook | — | Job CV from SOURCE. Writer is SOURCE. Cover when earned. Not a dump. |
| `customize-cv-freelance` | workflow overlay | `customize-cv` | Listing / marketplace. Not ATS Experience-first |
| `customize-cv-linkedin` | workflow overlay | `customize-cv` | Job LinkedIn. Default is no |
| `go-idioms` | language | — | Go 1.18–1.27 + 2024–2026 flatten layout |
| `typescript-idioms` | language | — | TypeScript 5–7 + 2024–2026 flatten layout |
| `python-idioms` | language | — | Python 3.10–3.15 + 2024–2026 flatten layout |
| `rust-idioms` | language | — | Rust 1.56–1.99 + 2024–2026 flatten layout |
| `rust-tokio` | platform | `rust-idioms` | Pin, spawn / JoinSet, select, mutex-across-await. Not a mio dump |
| `rust-axum` | platform | `rust-idioms` + `rust-tokio` | Pin, Router, extractors, serve. Not a tower-http dump |
| `rust-tauri` | platform | `rust-idioms` | Pin, capabilities, `#[tauri::command]`. Not a plugin dump |
| `rust-tauri-app-structure` | app-structure | `rust-tauri` | `src-tauri/` + `capabilities/`. Coding stays in `rust-tauri` |
| `rust-egui` | platform | `rust-idioms` | Pin, `eframe::App`, immediate-mode. Not an egui-plot dump |
| `rust-gpui` | platform | `rust-idioms` | Pin, `Application` / `Render`. Default no on a new tool |
| `rust-gpui-kit` | platform | `rust-gpui` | Pin `gpui-kit`, `init`, styled widgets. Not a widget dump |
| `rust-100-mistakes-avoid` | domain overlay | `rust-idioms` | Still-in-force mistakes. Not language-fixed rows. |
| `rust-unit-tests` | domain overlay | `rust-idioms` | Tables, tokio::test, what to skip. |
| `rust-backend` | domain overlay | `rust-idioms` | Inside a service. sqlx default; honor Diesel. |
| `rust-ddd` | domain overlay | `rust-backend` | Aggregates. Default is no. |
| `rust-mono-repo` | domain overlay | `rust-idioms` | How many `Cargo.toml`. Workspace only when earned. |
| `django` | platform | `python-idioms` | Pin, forms vs `save`, bulk vs signals. Not a DRF dump |
| `django-app-structure` | app-structure | `django` | `manage.py` / apps. Coding stays in `django` |
| `fastapi` | platform | `python-idioms` | Pin, `Depends` vs transaction, lifespan. Not a Starlette pin |
| `typescript-unit-tests` | domain overlay | `typescript-idioms` | Vitest / Jest / `node:test`, what to skip. Journeys stay `e2e-tests`. |
| `e2e-tests` | workflow / playbook | official Playwright skills (install) | When to add journeys; house locators. Not a Playwright dump. |
| `css-idioms` | language | — | Baseline 2022–2026 CSS + layers / tokens. Not a Sass or Tailwind fork |
| `svelte` | platform | `typescript-idioms` + Svelte plugin | Pin, experimental default-no, `$app/state`, `#lib` on Kit 3. Not a fork of the plugin |
| `sveltekit-app-structure` | app-structure | `svelte` | `src/routes` / `src/lib`. Coding stays in `svelte` + plugin |
| `go-100-mistakes-avoid` | domain overlay | `go-idioms` | Still-in-force mistakes. Not language-fixed rows. |
| `go-unit-tests` | domain overlay | `go-idioms` | Tables, synctest, fuzz, what to skip. Encore runner stays `encore-go`. |
| `go-backend` | domain overlay | `go-idioms` | Inside a service. sqlc default; honor GORM. Encore still owns process layout. |
| `go-ddd` | domain overlay | `go-backend` | Aggregates. Default is no. |
| `go-mono-repo` | domain overlay | `go-idioms` | How many `go.mod`. Encore stays one `encore.app`. |
| `typescript-mono-repo` | domain overlay | `typescript-idioms` | How many `package.json`. pnpm workspaces; Turbo earned. |
| `nestjs` | platform | `typescript-idioms` | Pin, pipes/guards, providers vs DB atomicity. Decorators override the language trap |
| `nestjs-app-structure` | app-structure | `nestjs` | `AppModule` / feature modules. Coding stays in `nestjs` |
| `encore-go` | platform | `go-idioms` | Layout, HTTP, log, errors, tests |
| `temporal-go` | platform | `go-idioms` | Inside workflow functions: determinism |
| `encore-go-app-structure` | app-structure | `encore-go` | Package layout. Coding stays in `encore-go`. |
| `temporal-go-app-structure` | app-structure | `temporal-go` | samples-go / OMS trees. Coding stays in `temporal-go`. |
| `encore-temporal-go-app-structure` | combined | both app-structure skills | Seam service. Use when `encore.app` **and** `go.temporal.io/sdk`. |

Stop-and-follow (already in the tree → that skill, not a new one):

| Detect | Follow |
| --- | --- |
| `encore.app` | `encore-go` + `encore-go-app-structure` (not `go-idioms` `cmd/`) |
| `go.temporal.io/sdk` without `encore.app` | `temporal-go` + `temporal-go-app-structure` |
| Both | `encore-temporal-go-app-structure` |
| `@sveltejs/kit` (`vite.config` `sveltekit()` or `svelte.config.*`) | `svelte` + `sveltekit-app-structure` |
| `svelte.config.*` without Kit | `svelte` (Vite). Do not add Kit as a drive-by |
| `encore.app` + Svelte UI | Encore skills for the API; `svelte` + `sveltekit-app-structure` for the UI; journeys: `e2e-tests` |
| `expo` in `package.json` | Official `expo/skills` (install — README **Start here**). Tests: `typescript-unit-tests` + `jest-expo`; journeys: `e2e-tests`. Do not fork into `skills/` |
| `next` in `package.json` | Project `AGENTS.md` + bundled `next` docs. Workflows: official `vercel/next.js` skills. Performance: `vercel-react-best-practices`. Look: `frontend-design`. Audit: `web-design-guidelines`. Tests: `typescript-unit-tests` + pin Testing guide; journeys: `e2e-tests`. Do not fork retired `next-skills` |
| web `react` without `next` or `expo` | Official `vercel-react-best-practices`. Look: `frontend-design`. Audit: `web-design-guidelines`. Tests: `typescript-unit-tests`. Do not flatten a Vite `src/` into Next `app/` |
| `encore.app` + `expo` | Encore skills for the API; `expo/skills` for the UI |
| `encore.app` + `next` | Encore skills for the API; Next `AGENTS.md` + `vercel/next.js` for the UI |
| Several `go.mod` / `go.work` | `go-mono-repo` |
| Several `package.json` / `pnpm-workspace.yaml` / `turbo.json` / `nx.json` | `typescript-mono-repo` |
| `Cargo.toml` / `*.rs` (coding) | `rust-idioms`. Kit: `git-repo-setup-rust` |
| `tokio` in deps | `rust-tokio` |
| `axum` in deps | `rust-axum` + `rust-tokio` (not `rust-idioms` Router) |
| `actix-web` / `warp` / Rocket | honor; thin handler `rust-backend`. Do not add axum |
| `tauri.conf.json` / `src-tauri/` | `rust-tauri` + `rust-tauri-app-structure` (not repo-root `src/main.rs`) |
| `eframe` / `egui` | `rust-egui` |
| `gpui-kit` / `gpui-component` | `rust-gpui-kit` + `rust-gpui` (do not also pin `gpui`) |
| `gpui` without the kit | `rust-gpui` |
| `dioxus` / `iced` / `slint` / Relm4 | honor; Desktop row on `rust-idioms`. Do not add Tauri / egui |
| Several `Cargo.toml` / `[workspace]` | `rust-mono-repo` |
| `next` + `expo` in one repo | `typescript-mono-repo`; coding stays Next `AGENTS.md` + `expo/skills` |
| Commit message / squash PR title | `conventional-commits` (official skill first) |
| Hooks, mise, just, `launch.json`, Zed debugger | `git-repo-setup` + language overlay |
| `*.test.ts` / vitest / jest (writing) | `typescript-unit-tests` |
| `*.py` / `pyproject.toml` (coding) | `python-idioms`. Kit: `git-repo-setup-python` |
| `manage.py` / `django` in deps | `django` + `django-app-structure` (not `python-idioms` `src/<name>/`) |
| `fastapi` / Starlette ASGI app | `fastapi`. Django already there → `django` |
| `@nestjs/core` | `nestjs` + `nestjs-app-structure` (not `typescript-idioms` `src/<noun>/`) |
| `playwright.config.*` / Cypress / e2e journeys | `e2e-tests` |
| `README.md` / health files / `docs/**/*.md` content | `create-readme-and-other-markdown-documentation` |
| CQRS / dual-write / cache / outbox | `source-of-truth` |
| schema / JSONB / `CREATE TABLE` / Prisma | `data-modeling` |
| UUID default / workflow id / slug | `identity` |
| endpoint / 4xx / pagination / `Idempotency-Key` | `api-contracts` |
| expand-contract / rename column / API v2 | `evolve-safely` |
| tenant / IDOR / public endpoint | `authz-boundaries` |
| slice vs map / heap / custom sort | `choose-collections` |
| design a system, no code yet | `requirement-to-architecture-to-design` |
| review this / code review | `review-change` |
| CV / resume / tailor to JD / ATS / base CV | `customize-cv` |
| Upwork / Fiverr / Toptal / LinkedIn Services / freelance profile | `customize-cv-freelance` |
| LinkedIn headline / About / Open to Work (job search) | `customize-cv-linkedin` |
| cover letter / covering letter | `customize-cv` ([cover.md](../customize-cv/cover.md)) |
| SOURCE.md / career dump / LinkedIn export notes | `customize-cv` ([career.md](../customize-cv/career.md)) |
| `*.css` / `<style>` / component CSS | `css-idioms`. Tailwind already there: honor. NativeWind setup: `expo-tailwind-setup` |
| web look / anti-slop / landing UI | Official `frontend-design`. Do not run it on Expo / RN |
| review UI / check accessibility / audit design | Official `web-design-guidelines` |

## Naming

Directory = YAML `name`. Lowercase hyphens. Max 64 chars.

| Pattern | Example | Not |
| --- | --- | --- |
| Durable noun | `go-idioms`, `python-idioms`, `rust-idioms`, `rust-tokio`, `rust-axum`, `rust-tauri`, `rust-egui`, `rust-gpui`, `rust-gpui-kit`, `encore-go`, `temporal-go`, `svelte`, `django`, `fastapi`, `nestjs` | `go-2026`, `rust-2026`, `svelte-typescript` |
| Pipeline | `requirement-to-architecture-to-design` | `rta`, `design-2026`, `helper` |
| Hub | `git-repo-setup` | `git-kit`, `repo-helpers` |
| Hub + facet | `git-repo-setup-go`, `git-repo-setup-rust`, `customize-cv-freelance` | `go-git-hooks` (hides the hub) |
| Domain overlay | `go-unit-tests`, `typescript-unit-tests`, `rust-unit-tests`, `go-backend`, `rust-backend`, `go-ddd`, `typescript-mono-repo` | Fusing into the parent |
| Avoid catalog | `go-100-mistakes-avoid` | `go-mistakes` (vague) |
| App-structure | `encore-go-app-structure`, `sveltekit-app-structure`, `django-app-structure`, `nestjs-app-structure`, `rust-tauri-app-structure` | `encore-go-layout`, `svelte-ui-kit-typescript` |
| Combined | `encore-temporal-go-app-structure` | Stuffing B into A's file |

Title may include the current line (`# Go 2026`). The **directory**
must survive next year.

Vague names (`helper`, `utils`, `tools`) are create-skill anti-patterns
here too.

## Sources (research)

1. **Official docs first.** Name the path in SKILL.md.
2. **Named starters / case studies**, then say what **not** to copy
   (ideas, not trees). Current stack:

   | Source | Take | Leave |
   | --- | --- | --- |
   | Encore `uptime`, `trello-clone`, `booking-system` | Service = package, systems as directories | A second `encore.app` |
   | `temporalio/samples-go`, `reference-app-orders-go` (OMS) | File split, Task Queue ownership, roles | OMS HTTP servers inside Encore |
   | `ardanlabs/service` | Data-oriented types, wiring at the edge, consumer-side interfaces | `api/` / `business/` / `foundation/` tree, Makefile, k8s kit |
   | Three Dots Labs Wild Workouts **DDD Lite** articles | Aggregates, VOs, events as values, Get/Save | `app/` / `domain/` / `adapters/`, Watermill, Firebase |
   | kubernetes `go.work` + `staging/` | Lockstep publish siblings | Copy unless you actually publish |
   | github/gitignore, Lefthook, mise, just docs | File bodies and pin commands | A second hook runner |
   | Svelte `kit/project-structure`, `sv create` | `src/routes`, `src/lib`, `#lib` on Kit 3 | Plugin runes catalog; Kit 2 `$lib` copied onto a 3.x pin |
| web.dev Baseline, MDN CSS | Baseline-gated nesting, color, motion, anchors | A Sass 7-1 tree; a Tailwind encyclopedia |
| Cargo book workspaces, edition guide, `cargo clippy --fix` | pin, edition, workspace inherit | A Clippy lint dump; hexagonal trees |

   A playbook: name the method (C4, ADR template, a named case study).
   Leave the vendor encyclopedia and the blog's folder schema.

3. **Version-gate on the pin** (code skills). Teach versions that exist.
   Do not bump `go.mod` / `typescript` / `rust-version` / the SDK to unlock a line.
   Playbooks: do not bump the chosen method to unlock a fashion.
4. **Write the modern form the first time.** Do not emit the old form
   and wait for a fixer.
5. **Solved vs still-in-force.** Overlay catalogs drop rows the parent
   already solved.
6. **Override, named.** Invariants are Hard rules. A child that fights
   the parent names the override.
7. **Do not fork vendor docs.** Plugins and
   `conventional-commit-message` stay upstream. Overlay the gap. README
   **Who wins**.

Formula on the SKILL.md lead:

```
Sources: <official docs>, starter <name>. Not their tree.
```

Stdlib-first / platform-first is the same instinct: **Need | Use | Do
not add**. Playbooks: do not add a second method the current one covers.

## Parent pointer and README

Adding an overlay is not only the new directory.

1. One line in the **parent** SKILL.md (and any sibling that would
   otherwise duplicate): `Service internals: go-backend.` Do not restyle
   those files.
2. A row in the lore README Skills table.
3. `make install` (copies, not symlinks).

Changing a skill: fill the gap in **that** file. Do not drive-by
rewrites of peers "for consistency" unless the user asked for a tighten
pass on those names.

## Who wins (do not vendor)

| Source | Owns | Do not also |
| --- | --- | --- |
| This repo | Practice in `skills/` (stack or playbook) | Copy plugin encyclopedias into `skills/` |
| This repo `css-idioms` | Baseline-gated CSS | A Sass 7-1 dump; a Tailwind fork; Chromium-only `if()` as default |
| Encore / Temporal / Svelte Cursor plugins | Live MCP, official vendor how-tos | `npx add-skill` of the same vendor |
| Svelte plugin | Runes, autofixer, live docs | A lore `svelte-core-bestpractices` |
| This repo `svelte` / `sveltekit-app-structure` | Pin, experimental default-no, Kit tree | A runes catalog; Kit 3 APIs on a 2.x pin |
| `conventional-commit-message` | Commit **format** | A lore fork of its type table |
| Official `expo/skills` | Expo / RN-with-Expo pin, Router tree, native UI, EAS | A lore `expo-overview` or `expo-router` |
| Official `frontend-design` | Web look / anti-slop | A lore fork; Expo / RN screens (use `expo/skills`) |
| Official `vercel-react-best-practices` | Web React / Next performance | A lore dump of Vercel's rule files |
| Official `web-design-guidelines` | Web UI audit (a11y, spacing, focus) | `anti-ui-slop` clones; a lore HIG dump |
| Next `AGENTS.md` + bundled docs | App Router, caching APIs, pin-matched docs | A lore Next encyclopedia; retired `next-skills` |
| Official `vercel/next.js` skills | `next-dev-loop`, Cache Components / Partial Prefetching workflows | Recopying those into `skills/` |
| This repo `typescript-unit-tests` | What to test in TypeScript | A Jest / Vitest encyclopedia |
| This repo `e2e-tests` | When to add journeys; house locators | A lore Playwright API dump |
| Official Playwright skills | CLI, codegen, traces | LambdaTest / QASkills packs; a lore fork |
| This repo `django` / `django-app-structure` | Django pin, ORM lifecycle, `startproject` tree | A skills.sh Django pack; DRF dump unasked |
| This repo `fastapi` | FastAPI pin, lifespan, `Depends` vs transaction | A Starlette pin next to FastAPI; a FastAPI dump |
| This repo `nestjs` / `nestjs-app-structure` | Nest pin, pipes vs DB, module tree | A skills.sh Nest pack; Nest on a 40-line worker |
| This repo `rust-idioms` / `rust-backend` / `rust-mono-repo` | Rust pin, sqlx/Diesel, workspace | A Clippy encyclopedia; hexagonal `domain/` as default |
| This repo `rust-tokio` / `rust-axum` | Tokio / axum pin, spawn, Router | A tower-http dump; `axum-app-structure` tree |
| This repo `rust-tauri` / `rust-tauri-app-structure` | Tauri 2 pin, capabilities, `src-tauri/` | A `tauri-skills` pack fork; Electron restyle |
| This repo `rust-egui` / `rust-gpui` / `rust-gpui-kit` | eframe / GPUI / `gpui-kit` pin | An egui-plot dump; GPUI on a greenfield tool; a widget encyclopedia |
| This repo `rust-unit-tests` | What to test in Rust | An rstest / mockall dump |

`make uninstall` would wipe a fork. You would be maintaining vendor
docs. Overlay the gap (`conventional-commits`) or point at the plugin.

## Install

Skills live at repo-root `skills/<name>/` (public skill-library layout).
`make install` copies each directory to `~/.cursor/skills`. Re-run after
every change. `make status` reports drift. Do not create skills in
`~/.cursor/skills-cursor/`.
