# Internals

Canonical shapes. Gate on `Cargo.toml` and [SKILL.md](SKILL.md).
Language: `rust-idioms`. Router: `rust-axum`. Runtime: `rust-tokio`.
Aggregates: `rust-ddd`.

## Handler

```rust
async fn get_item(
    State(st): State<AppState>,
    Path(id): Path<String>,
) -> Result<Json<Item>, AppError> {
    let item = st.items.get(&id).await?;
    Ok(Json(item))
}
```

Extract → one call → map sentinels to status. `Router` / extractors:
`rust-axum`. Honor `actix-web` (`web::Data` / `web::Path`) if that is
the crate. Do not restyle to axum as a drive-by.

- `AppState` holds deps (pool, store). Constructed in `main`.
- `AppError` maps `Error::NotFound` → 404, `Error::Conflict` → 409,
  else 500 and `tracing::error!` the 500. Do not stringify `err` into
  the client body.
- Identity is an argument, not a magic `Extension` the domain fishes
  out.

## Persistence

Declared where it is **used**:

```rust
pub trait ItemStore: Send + Sync {
    async fn get(&self, id: &str) -> Result<Item, Error>;
    async fn save(&self, item: &Item) -> Result<(), Error>;
}

#[derive(Clone, Debug)]
pub struct Item {
    pub id: String,
    pub name: String,
}

#[derive(Debug, thiserror::Error)]
pub enum Error {
    #[error("item not found")]
    NotFound,
    #[error("save item: {0}")]
    Db(#[from] sqlx::Error),
}
```

Bare `async fn` on the trait (1.75+) when the store is generic
(`S: ItemStore`) and never `dyn`. `dyn ItemStore` still needs
`#[async_trait]` or a boxed future — only then. Do not add
`async-trait` for static dispatch.

```rust
pub struct ItemSql {
    pool: sqlx::PgPool,
}

impl ItemSql {
    pub async fn get(&self, id: &str) -> Result<Item, Error> {
        let row = sqlx::query_as!(Item, "SELECT id, name FROM items WHERE id = $1", id)
            .fetch_optional(&self.pool)
            .await?;
        row.ok_or(Error::NotFound)
    }
}
```

- Two or three methods. Add a method when a caller needs it.
- Fake: an in-memory `HashMap` behind a `tokio::sync::Mutex` in the
  test module. Same trait.
- Transactions: a method that takes a closure, or a small unit-of-work
  type. Do not pass `Transaction<'_, Postgres>` into domain functions.
- sqlx: map `RowNotFound` / `None` from `fetch_optional` → `NotFound`
  before they leave the store.
- CRUD with no rules: the handler may call sqlx directly. Introduce
  `ItemStore` when a test or a rule needs it — not a folder named
  `repository`.

## Diesel (honor only)

When `diesel` is already in `Cargo.toml`. Do not add it. Do not
restyle it to sqlx as a drive-by. `filter` by id **and** tenant. Map
`OptionalExtension` / `NotFound` at the store. Diesel migrations stay
Diesel.

## Shutdown

Signal: `rust-tokio`. `with_graceful_shutdown`: `rust-axum`. After
drain: close the pool (`pool.close().await`). Shutdown timeout:
`tokio::time::timeout` around drain. Do not use the cancelled signal
as that timeout parent.

## Probes

```rust
async fn livez() -> StatusCode { StatusCode::OK }

async fn readyz(State(st): State<AppState>) -> StatusCode {
    match sqlx::query("SELECT 1").execute(&st.pool).await {
        Ok(_) => StatusCode::OK,
        Err(_) => StatusCode::SERVICE_UNAVAILABLE,
    }
}
```

`/livez` has no I/O. `/readyz` pings. A slow DB must not restart a
live pod.
