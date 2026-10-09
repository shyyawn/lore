# DDD Lite

Canonical shapes. Gate on the earn checklist in [SKILL.md](SKILL.md).
Persistence wiring: `rust-backend` `internals.md`.

## Aggregate

Methods are the API. Invalid combinations cannot be constructed. Name
methods in the ubiquitous language (`cancel`, `confirm`), not CRUD
(`set_status`). Errors name the rule (`Error::AlreadyCanceled`).

```rust
use std::time::SystemTime;

pub struct Training {
    id: TrainingId,
    user_id: UserId,
    when: SystemTime,
    canceled: bool,
}

impl Training {
    pub fn new(
        id: TrainingId,
        user_id: UserId,
        when: SystemTime,
        now: SystemTime,
    ) -> Result<Self, Error> {
        if when <= now {
            return Err(Error::NotInFuture);
        }
        Ok(Self { id, user_id, when, canceled: false })
    }

    pub fn cancel(&mut self, reason: String) -> Result<Event, Error> {
        if self.canceled {
            return Err(Error::AlreadyCanceled);
        }
        self.canceled = true;
        Ok(Event::TrainingCanceled { id: self.id.clone(), reason })
    }
}
```

- Private fields that have rules. Map to a DTO at the HTTP / sqlx
  boundary.
- `new` / methods return typed errors. Handlers map them
  (`rust-backend`).
- Table-test the methods (`rust-unit-tests`). Do not test SQL in the
  same test as "cannot cancel twice".
- Time: pass `now`. Do not add a clock trait only to freeze
  `SystemTime::now`.

No aggregate: a row you only get/save with no method that can fail.
That corner stays `rust-backend` even if this module has an aggregate
next to it.

## Value object

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct Money {
    cents: i64,
    currency: String,
}

impl Money {
    pub fn new(cents: i64, currency: String) -> Result<Self, Error> {
        if cents < 0 || currency.is_empty() {
            return Err(Error::InvalidMoney);
        }
        Ok(Self { cents, currency })
    }

    pub fn add(&self, other: &Self) -> Result<Self, Error> {
        if self.currency != other.currency {
            return Err(Error::CurrencyMismatch);
        }
        Ok(Self {
            cents: self.cents + other.cents,
            currency: self.currency.clone(),
        })
    }
}
```

Equal by value. No `id`. Never `f64` for money
(`rust-100-mistakes-avoid` #28). IDs: a newtype
(`struct TrainingId(String)`) once two ID kinds exist.

## Repository

Collection of aggregates. Same consumer-side rule as `rust-backend`:

```rust
pub trait TrainingStore: Send + Sync {
    async fn get(&self, id: &TrainingId) -> Result<Training, Error>;
    async fn save(&self, t: &Training, events: &[Event]) -> Result<(), Error>;
}
```

`save` persists the aggregate **and** outbox rows in one transaction.
Do not publish to a bus then save. Dual-write: `source-of-truth`.

sqlx / Diesel rows map to `Training` here. They do not leak. `NotFound`
is a store error, not a domain "cannot cancel".

## Event

A value. `None` / empty slice = nothing happened. Consumers are
idempotent (at-least-once). Do not put a bus in `cancel`.
