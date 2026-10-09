---
name: rust-ddd
description: >-
  Reviews and rewrites Rust when the domain has invariants worth
  protecting (DDD Lite: aggregates, value objects, domain events,
  repositories as collections). Use when the user mentions DDD,
  aggregate, bounded context, ubiquitous language, domain events, or
  CQRS; not for CRUD endpoints. Overlay on rust-backend. Default is no
  — earn the aggregate first.
---

# Rust DDD Lite 2026

Rich domain only. Default is **no**. Internals and flatten layout:
`rust-backend`. Language: `rust-idioms`. HTTP: `rust-axum`. Tests:
`rust-unit-tests`. Patterns: [lite.md](lite.md).

Sources: Three Dots Labs Wild Workouts and the **DDD Lite** articles
(aggregates, value objects, domain events, repositories). Not their
`app/` / `domain/` / `adapters/` trees, Watermill, or Firebase.

## First step

1. Read `Cargo.toml`. Match the module that is already there.
2. Run the earn checklist below. If every line is "no", stop and stay
   on `rust-backend`.
3. Put new types **in that crate** (or a submodule without HTTP). Do
   not add hexagonal folders on a greenfield app.

## Earn an aggregate

Copy this checklist. Tick **yes** on at least two, or stop.

```
Earn DDD Lite:
- [ ] Two+ fields must change together or the entity is invalid
- [ ] A rule HTTP/SQL would forget (capacity, already-cancelled, paid-twice)
- [ ] Identity that outlives a single request
- [ ] Another module must react without importing this one (domain event)
- [ ] Read model has actually diverged from the write model (CQRS — see `source-of-truth`)
```

CRUD with required-field validation is **not** an aggregate. A struct
with getters is not DDD. A folder named `domain` is not a bounded
context. The same crate may mix a CRUD corner and one aggregate. Do
not DDD the CRUD to look consistent.

## DDD Lite (do these)

| Pattern | Meaning in Rust |
| --- | --- |
| Bounded context | Crate or `src/<noun>.rs` that compiles without axum |
| Aggregate | One type whose methods are the only way to mutate a cluster. Private fields when an invariant exists. Constructor `Training::new` returns `Result<Self, Error>`. Methods named in the ubiquitous language (`cancel`, not `set_status`) |
| Value object | `Money`, `Email`, `TrainingId` — equal by value, no identity, invalid states unrepresentable |
| Repository | Collection of **aggregates**: `get` / `save`. Not `Store<T>`, not per-column setters. sqlx rows map here, they do not leak |
| Domain event | A **value returned** from the method that caused it (`Result<Option<Event>, Error>`; `None` = nothing). No bus inside the aggregate |
| Application / command | `rust-backend` handler: load → call method → `save` (aggregate + outbox, one tx). No rules here |

Full shapes: [lite.md](lite.md).

## Do not reach for (yet)

| Skip | Until |
| --- | --- |
| CQRS, two models, separate read DB | A query cannot be answered from the write model without wrecking it — see `source-of-truth` |
| Process manager / saga class | You already have a real multi-step process |
| Event bus for in-process calls | A function call still works |
| Hexagonal `domain/` `usecase/` `adapter/` | The repo already has them, or an import cycle forced a port |
| Shared `common` kernel crate | Duplicate a 10-line `Email` before coupling two contexts |
| Aggregate per table | Tables that always change together stay one aggregate |

Wild Workouts introduced CQRS in a **later** refactor, not on day one.
Copy that order.

## Where it lives

```
src/training.rs        # aggregate + VOs + events
src/store.rs           # get/save the aggregate
src/http.rs            # extract, call, save
```

The domain file must not import axum, sqlx types, or install tracing
subscribers. Persistence maps `NotFound`; it does not decide "can
cancel".

## Review workflow

```
Rust DDD Lite:
- [ ] Earn checklist passed — else revert to rust-backend
- [ ] Mutation only through aggregate methods; new() validates
- [ ] VOs for money/IDs/status with rules; integer cents, not float
- [ ] Repository get/save of the aggregate, not CRUD of rows
- [ ] Events are values **returned** from methods; save persists aggregate + outbox in one tx
- [ ] Consumers of events are idempotent (at-least-once)
- [ ] Bounded context = existing crate / src/<noun>, not new folders
- [ ] No CQRS unless read/write models already diverged (see `source-of-truth`)
```

## LLM traps — never generate these

- Hexagonal trees on a greenfield `rust-idioms` crate
- Anemic "entity" (`set_status`, public fields, no constructor check)
- `trait Repository<T> { get, list, update, delete }`
- Domain module importing axum or `sqlx::PgPool`
- Event bus / NATS for a call in the same process
- Publishing after `save` as the reliable path (dual-write). Outbox in the same tx
- Clock traits only to freeze time — pass `Instant` (`rust-unit-tests`)
- Returning sqlx row types as the aggregate
- CQRS + separate read DB on the first endpoint
- Getters/setters for DDD flavour (`rust-100-mistakes-avoid` #4)
- A second crate so two crates share the aggregate's tables

## Do not

- Load this skill for a health check, CRUD list, or config change.
- Duplicate `rust-backend` handler/shutdown recipes.
- Restyle a working flat service into DDD as a drive-by.
- Teach Evans encyclopedia (sagas, anti-corruption layers, event
  sourcing) unless the repo already has them.
