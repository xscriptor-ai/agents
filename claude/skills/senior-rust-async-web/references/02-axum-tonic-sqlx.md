# axum, tonic, sqlx, and HTTP Clients

Scope: axum 0.8 routers/extractors/state/errors/streaming, tonic 0.14 services and interceptors, sqlx 0.9 pools/transactions/migrations/offline mode, reqwest 0.13 clients, retries/timeouts/idempotency, and integration testing.

## axum 0.8 essentials

```rust
use axum::{Router, routing::get, extract::{State, Path}, response::Json};

#[derive(Clone)]
struct AppState { db: sqlx::PgPool, http: reqwest::Client }

async fn get_user(State(s): State<AppState>, Path(id): Path<i64>)
    -> Result<Json<User>, AppError> {
    let user = queries::user_by_id(&s.db, id).await?.ok_or(AppError::NotFound)?;
    Ok(Json(user))
}

fn app(state: AppState) -> Router {
    Router::new()
        .route("/users/{id}", get(get_user))
        .nest("/api", api_routes())
        .with_state(state)
}
```

- Path syntax is `/{id}` (since 0.7); the old `/:id` is gone.
- Handlers are plain `async fn`; **no `async_trait`**. Return `impl IntoResponse` or `Result<T, E: IntoResponse>`.
- `State<T>` requires `T: Clone + Send + Sync + 'static`; build the `Arc`/pool/client once, not per request.
- `Router::new()` merges routes; `nest` prefixes; `merge` combines routers.
- `Router::layer` applies to routes added before it; `route_layer` only to matched routes (auth).
- `Extension<T>` for less-typed injection; prefer `State`.

### Extractors

| Extractor | Source | Notes |
|---|---|---|
| `Path<T>` | URL path | tuple or serde struct |
| `Query<T>` | query string | `serde::Deserialize` |
| `Json<T>` | body | must be last; rejects on error |
| `Form<T>` | urlencoded body | must be last |
| `State<T>` | router state | `Clone` |
| `HeaderMap`, `TypedHeader` | headers | `axum-extra` for typed |
| `Multipart` | multipart | bound the total size |
| `WebSocketUpgrade` | upgrade | then `on_upgrade` |

- Body-consuming extractors (`Json`, `Form`, `Multipart`) must be the final argument.
- Implement `FromRequestParts` (no body) or `FromRequest` (consumes body) for auth/api-key extractors.
- A custom rejection (`IntoResponse`) gives you consistent error bodies.

### State and errors

```rust
use axum::{http::StatusCode, response::{IntoResponse, Response}, Json};

pub enum AppError {
    NotFound,
    Validation(String),
    Db(sqlx::Error),
    Upstream(reqwest::Error),
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let (status, msg) = match self {
            AppError::NotFound => (StatusCode::NOT_FOUND, "not found".to_string()),
            AppError::Validation(m) => (StatusCode::BAD_REQUEST, m),
            _ => (StatusCode::INTERNAL_SERVER_ERROR, "internal error".to_string()),
        };
        (status, Json(serde_json::json!({ "error": msg }))).into_response()
    }
}

impl From<sqlx::Error> for AppError { fn from(e: sqlx::Error) -> Self { AppError::Db(e) } }
```

- Never leak internal error strings to clients; log the source, return a stable code.
- Map DB "not found" (`RowNotFound`) to 404/domain error explicitly.
- One `IntoResponse` impl keeps status/body consistent.

### Streaming and SSE

- `axum::response::sse::{Sse, Event}` for server-sent events; keep-alive comments to survive proxies.
- `Body::from_stream` for chunked responses; respect client disconnect (`async_stream` or a channel).
- Apply body limits to uploads; stream large uploads to disk/object storage rather than buffering.
- For long streams, add a heartbeat and a server-side idle timeout.

## tonic 0.14

```rust
tonic::include_proto!("helloworld");

#[tonic::async_trait]
impl greeter_server::Greeter for MyGreeter {
    async fn say_hello(&self, req: Request<HelloRequest>)
        -> Result<Response<HelloReply>, Status> {
        let name = req.into_inner().name;
        Ok(Response::new(HelloReply { message: format!("hello {name}") }))
    }
}

let svc = GreeterServer::new(MyGreeter::default());
tonic::transport::Server::builder()
    .add_service(svc)
    .serve_with_shutdown(addr, token.cancelled_owned())
    .await?;
```

- Generate code with `tonic-build` 0.14 + `prost` 0.14 in `build.rs`.
- `Status` is the gRPC error type; map domain errors to the right `Code` (`NotFound`, `InvalidArgument`, `PermissionDenied`, `Unavailable`).
- Deadlines: clients set `Request::set_timeout`; servers should honor `grpc-timeout` and enforce their own.
- Interceptors (`tonic::service::Interceptor`) for auth/tracing; tower layers also work because tonic is a tower service.
- `serve_with_shutdown` accepts a future; wire the same `CancellationToken` as the HTTP server.
- Streaming: server/client/bidi streams; cap message size (`max_decoding_message_size`) and apply backpressure.
- Sharing one port with axum: `tonic_web`/`axum` route or a tower `Steer` service; verify the current integration pattern upstream.

## sqlx 0.9

```rust
use sqlx::postgres::PgPoolOptions;

let pool = PgPoolOptions::new()
    .max_connections(20)
    .acquire_timeout(std::time::Duration::from_secs(5))
    .idle_timeout(std::time::Duration::from_secs(600))
    .max_lifetime(std::time::Duration::from_secs(1800))
    .connect(&db_url).await?;

let user = sqlx::query_as!(User,
    "SELECT id, email, created_at FROM users WHERE id = $1", id)
    .fetch_optional(&pool).await?;
```

### Features

- Since 0.9, runtime and TLS are split: enable `runtime-tokio` plus a TLS feature (e.g. `tls-rustls-aws-lc-rs`) and the DB driver (`postgres`, `mysql`, `sqlite`).
- `macros` for `query!`/`query_as!` compile-time checking.
- Do not enable multiple runtimes/TLS backends at once.

### Pools

- Size from DB limits and concurrency budget, not "one per task". Start with `cores * 2 + effective_spindles`, measure lock contention.
- `acquire_timeout` prevents request pileup when the pool is exhausted.
- `max_lifetime`/`idle_timeout` recycle connections; set `test_before_acquire` or a `before_acquire` hook for flaky networks.
- One pool per database, shared via `State`; never create a pool per request.

### Transactions

- `let mut tx = pool.begin().await?; ...; tx.commit().await?;` — dropping rolls back.
- Keep transactions short; never hold one across an HTTP call or user think-time.
- Use `SELECT ... FOR UPDATE` deliberately; document isolation expectations.

### Compile-time checks and offline builds

- `query!` needs a live `DATABASE_URL` at build time **or** `cargo sqlx prepare` + committed `.sqlx/` + `SQLX_OFFLINE=true` in CI.
- Prefer `query_as!` with explicit column lists; avoid `SELECT *`.
- `FromRow` + `#[sqlx(rename = "...")]` for mapping.

### Migrations

- `sqlx migrate add <name>`; apply with `sqlx migrate run` or `Migrator::new(...).run(&pool)` at boot (careful with multiple replicas — use a one-shot job or advisory lock).
- Forward-only and immutable once applied. Additive expansion (nullable column -> backfill -> constraint) for rolling deploys.
- Test migrations against a disposable DB in CI (testcontainers).

## reqwest 0.13 clients

```rust
let http = reqwest::Client::builder()
    .timeout(std::time::Duration::from_secs(10))
    .connect_timeout(std::time::Duration::from_secs(3))
    .pool_max_idle_per_host(32)
    .build()?;
```

- Build one `Client` per upstream and share it (connection pooling); `Client` is `Clone`.
- Set connect and total timeouts; add a per-call `.timeout(...)` override for slow endpoints.
- Retry only idempotent requests; use jittered exponential backoff and a retry budget (`tower::retry`, `reqwest-retry`).
- Add `Idempotency-Key` for unsafe retries; make server handlers idempotent.
- Limit response body size for untrusted upstreams; stream large downloads.
- TLS: `rustls-tls` (aws-lc-rs) is the modern default; keep roots updated.

## Timeouts, retries, idempotency

| Layer | Timeout |
|---|---|
| Client connect | 1-3 s |
| Client total | per-upstream SLO |
| Server request | < client total (so the client gets an answer) |
| DB acquire | 5 s |
| DB query | per-query statement timeout |
| Drain | `terminationGracePeriodSeconds` - margin |

- Retries belong at the client of the failing dependency; the server should shed load, not amplify it.
- Use a circuit breaker for persistently failing upstreams.
- Propagate deadlines (gRPC `grpc-timeout`, `tower` timeouts) so downstream work is abandoned.

## Testing

- `tower::ServiceExt::oneshot(router, request)` to call the router without a socket.
- `#[tokio::test]` for async tests; `tokio::time::pause` for timeout/backoff tests.
- `testcontainers` (0.28.x) for real Postgres/MySQL in CI; `sqlx::test` for per-test databases.
- `wiremock`/`httpmock` for upstream stubs; assert retries and idempotency.
- Snapshot response bodies with `insta`; assert status codes and error shapes.
- Load test with `k6`/`oha`/`criterion` before trusting microbenchmarks.

## Anti-Patterns

- `async_trait` on axum 0.8 handlers (not needed; can break extractors).
- Body-consuming extractor not last.
- Creating a pool or `reqwest::Client` per request.
- `to_string()`-ing DB errors into HTTP responses.
- `SELECT *` and positional `FromRow` assumptions.
- Editing applied migrations; running migrations concurrently from every replica.
- Unbounded retries on non-idempotent POSTs.
- No connect timeout on clients (hangs on blackholed hosts).
- Buffering large uploads/downloads in memory.

## Checklist

- [ ] axum path syntax `/{id}`, no `async_trait`, state is `Clone + Send + Sync`.
- [ ] One `AppError` maps to stable status codes; internals logged, not returned.
- [ ] Streaming endpoints bound size and handle disconnect.
- [ ] tonic `Status` codes mapped; deadlines set and honored; message sizes capped.
- [ ] One sqlx pool sized to the DB; acquire/query timeouts set.
- [ ] `sqlx prepare` cache committed or live DB available at build.
- [ ] Migrations forward-only, applied once per deploy, tested in CI.
- [ ] Shared `reqwest::Client` with connect + total timeouts; retries only idempotent.
- [ ] Integration tests use `oneshot`, testcontainers, and upstream stubs.
