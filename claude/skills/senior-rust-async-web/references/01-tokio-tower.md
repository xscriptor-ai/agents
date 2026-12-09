# Tokio Runtime and tower Middleware

Scope: runtime selection and tuning, task ownership, `JoinSet`/`TaskTracker`, cancellation safety, channels and backpressure, `select!`, tower `Service`/`Layer`, the tower-http stack, graceful shutdown, and instrumentation hooks.

## Runtime selection

| Shape | Runtime |
|---|---|
| Network service | `#[tokio::main]` (multi-thread by default) |
| CLI, one-shot batch | `#[tokio::main(flavor = "current_thread")]` or a manual `Runtime` |
| CPU + IO mix | multi-thread + `spawn_blocking` for CPU/bursty blocking |
| Latency-sensitive isolation | separate runtime(s) per workload class |

```rust
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let h = tokio::spawn(async { /* ... */ });
    h.await??;
    Ok(())
}
```

Worker threads default to the number of cores. Raise `worker_threads` only with evidence (e.g., many blocking-ish syscalls); otherwise it just increases contention. Set `thread_keep_alive` and consider `max_blocking_threads` to bound the blocking pool.

## Tasks and structured concurrency

- `tokio::spawn` detaches: if you do not retain the `JoinHandle` or track it, you cannot observe panics or await completion.
- `JoinSet` for a dynamic set of tasks you will join; `TaskTracker` (tokio-util) for long-lived tasks closed on shutdown.
- Tasks that return `Result` must have their errors handled at the join site; a detached task's panic is only visible via its handle.

```rust
use tokio_util::task::TaskTracker;

let tracker = TaskTracker::new();
for job in jobs {
    tracker.spawn(async move { process(job).await });
}
tracker.close();
tracker.wait().await; // all tasks done
```

- `JoinSet::join_next` returns `Option<Result<T, JoinError>>`; `JoinError` distinguishes panic from cancellation.
- Never spawn in a loop without a bound; a `Semaphore` permit held by the task caps concurrency.

## Cancellation safety

A future is cancel-safe if dropping it cannot corrupt state. `select!` and `timeout` drop the losing branch.

| Operation | Cancel-safe? | Note |
|---|---|---|
| `mpsc::Receiver::recv` | yes | no message lost |
| `oneshot::Receiver` | yes | sender observes closure |
| `broadcast::Receiver::recv` | yes | lag handled explicitly |
| `TcpStream::read`/`write_all` | partial | `read` may lose buffered bytes on drop; `write_all` may partially write |
| `AsyncReadExt::read_exact` | no | dropping loses progress |
| `sqlx` query | usually | transaction state depends on drop -> rollback |
| HTTP request | yes at call level | server may still process; make idempotent |

Rules:

- In `select!`, handle every branch; add `else`/timeout so the loop cannot spin.
- Prefer `tokio::select! { biased; ... }` only when priority is intentional.
- For non-cancel-safe work, `tokio::spawn` it and await the handle; then cancellation = detach, not corrupt.
- Use `CancellationToken` for cooperative cancellation and check it at await points.

## Channels and backpressure

| Need | Channel |
|---|---|
| Point-to-point job queue | `mpsc` (bounded) |
| Request/response | `oneshot` |
| Latest state | `watch` |
| Fan-out events | `broadcast` (handle `RecvError::Lagged`) |
| Multi-producer state | `watch`/`Arc<RwLock>` |

- Always bound `mpsc`; unbounded queues convert overload into OOM. `send().await` backpressures producers.
- `broadcast` drops for slow subscribers; log lag and resync from source, do not silently skip.
- `watch` coalesces; fine for config/metrics, wrong for counted events.
- Do not hold a lock across `send().await`; snapshot then send.

## select!

```rust
loop {
    tokio::select! {
        _ = token.cancelled() => break,
        msg = rx.recv() => match msg {
            Some(m) => handle(m).await,
            None => break,
        },
        res = &mut inflight, if !inflight_done => { /* ... */ }
    }
}
```

- Every branch must be cancel-safe; prefer `recv` over `recv_many` unless you need batching.
- Avoid `select!` inside tight loops without progress guarantees (empty branches -> busy loop).
- Use `tokio::time::sleep` as a timeout branch, not `select!` over two blocking calls.

## tower: Service and Layer

- `tower::Service<Request>` is the composable async request/response abstraction; axum routes and tonic services are services.
- A `Layer` wraps a service to produce another service: `layer.service(inner)`.
- `ServiceBuilder::new().layer(A).layer(B).service(svc)` => `A(B(svc))`: `A` sees the request first and the response last.
- `ServiceExt::oneshot`/`ready` for calling and testing services.

```rust
use tower::ServiceBuilder;
use tower_http::{trace::TraceLayer, timeout::TimeoutLayer, compression::CompressionLayer};

let svc = ServiceBuilder::new()
    .layer(TraceLayer::new_for_http())
    .layer(TimeoutLayer::new(std::time::Duration::from_secs(30)))
    .layer(CompressionLayer::new())
    .service(router);
```

### Recommended tower-http stack

| Layer | Purpose | Notes |
|---|---|---|
| `SetRequestIdLayer` + `PropagateRequestIdLayer` | correlation | use a UUID generator; propagate to clients |
| `TraceLayer` | spans per request | pair with `tracing` |
| `CatchPanicLayer` | turn panics into 500 | never leak panic text |
| `TimeoutLayer` | total deadline | returns 408/504; map to your error |
| `ConcurrencyLimitLayer` | cap in-flight | pairs with `LoadShedLayer` |
| `LoadShedLayer` | reject when saturated | fail fast with 503 |
| `CompressionLayer` | gzip/br | skip for already-compressed bodies |
| `RequestBodyLimitLayer` | body size cap | reject early |
| `CorsLayer` | browser cross-origin | explicit origins, not `*` with credentials |
| `ServeDir`/`ServeFile` | static assets | prefer a CDN in production |

- Timeout before or after concurrency limit? Time out waiting in queue too: put `Timeout` outside `ConcurrencyLimit` so queue time counts.
- `Router::route_layer` applies only to matched routes; use it for auth so 404s are not authenticated.
- Layers that mutate the body must preserve content type/length; prefer tower-http implementations.

### Writing a Layer

- Implement `Layer<S>` returning a `Service`; keep state in `Clone` structs.
- Use `tower::BoxError` (`Box<dyn Error + Send + Sync>`) for generic middleware errors.
- Propagate readiness; do not busy-poll the inner service.
- Test with `ServiceExt::oneshot` and a mock inner service.

## Graceful shutdown

Order of operations:

1. Receive SIGTERM/SIGINT (`tokio::signal`).
2. Flip readiness to false so the load balancer drains.
3. Stop accepting new connections (`with_graceful_shutdown`).
4. Let in-flight requests finish, bounded by a deadline.
5. Cancel background tasks (`CancellationToken`), then `TaskTracker::wait`.
6. Close DB pools (`pool.close().await`) and HTTP clients.
7. Flush telemetry exporters; exit non-zero on timeout.

```rust
use tokio_util::sync::CancellationToken;

async fn shutdown_signal(token: CancellationToken) {
    let ctrl_c = async { tokio::signal::ctrl_c().await.expect("ctrl_c") };
    #[cfg(unix)]
    let term = async {
        tokio::signal::unix::signal(tokio::signal::unix::SignalKind::terminate())
            .expect("SIGTERM").recv().await;
    };
    #[cfg(not(unix))]
    let term = std::future::pending::<()>();
    tokio::select! { _ = ctrl_c => {}, _ = term => {} }
    token.cancel();
}
```

- Kubernetes `terminationGracePeriodSeconds` must exceed your drain deadline plus telemetry flush.
- Readiness/liveness are separate endpoints; only readiness flips during drain.
- Make request handlers idempotent; a client retry across drain must be safe.
- Background consumers: finish the current message, then stop; commit offsets before exit.

## Instrumentation hooks

- `tracing` spans at the edge, one span per request/job, propagated via `TraceLayer` and `tracing-opentelemetry`.
- Log fields as structured key/values, not formatted strings.
- Metrics: request count/latency histogram by route+status, in-flight gauge, pool saturation, queue depth, task count.
- Avoid high-cardinality labels (user id, raw path); aggregate.
- See the `observability` pack for the full model.

## Anti-Patterns

- `tokio::spawn` without tracking; panics and errors disappear.
- Unbounded `mpsc` between producer and consumer.
- Blocking (`std::fs`, heavy CPU, `reqwest::blocking`) on the runtime.
- `Mutex` guard held across `.await` (deadlock risk with multi-thread).
- `select!` with non-cancel-safe branches (`read_exact`).
- Timeout layer inside body streaming that truncates responses.
- Auth as a global `layer` that also runs on 404s, or after body parsing.
- Shutdown that aborts in-flight requests immediately.
- One giant runtime for latency-critical and batch work.

## Checklist

- [ ] Runtime flavor and thread counts chosen deliberately.
- [ ] All tasks tracked (`JoinSet`/`TaskTracker`) and errors handled.
- [ ] Every `select!`/`timeout` branch is cancel-safe or spawned.
- [ ] Channels bounded; lag/overflow handled.
- [ ] tower layers ordered and tested; auth uses `route_layer`.
- [ ] Timeouts, concurrency, load-shed, and body limits configured.
- [ ] Shutdown drains with a deadline, closes pools, flushes telemetry.
- [ ] Readiness flips before drain; liveness stays green until exit.
- [ ] Instrumentation in place before load testing.
