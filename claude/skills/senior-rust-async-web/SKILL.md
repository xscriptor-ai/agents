---
name: senior-rust-async-web
description: 'Rust async web pack (2026): Tokio 1.54 runtime, axum 0.8, tonic 0.14
  gRPC, tower/tower-http 0.5/0.7 middleware, sqlx 0.9, reqwest 0.13, and hyper 1.x.
  Covers runtime tuning, structured concurrency, cancellation, graceful shutdown,
  extractors, middleware order, streaming, retries/timeouts, and connection pools.
  Use when building or reviewing Rust HTTP/gRPC services, async workers, or tower-based
  middleware.'
---

# Rust Async Web Services

Reference pack for production Rust network services: Tokio runtime, axum and tonic, tower middleware, sqlx pools, HTTP clients, streaming, and shutdown. Depth lives in `references/`.

## Baseline (2026)

- **Tokio 1.54.x**: multi-threaded runtime, `JoinSet`, `CancellationToken` + `TaskTracker` via `tokio-util`, `select!`, sync channels.
- **axum 0.8.x** on **hyper 1.x** and **tower 0.5.x**; path syntax is `/{id}`, handlers do not use `async_trait`. axum 0.9 may land — verify before a major bump.
- **tonic 0.14.x** (MSRV 1.88) with prost 0.14 and tonic-build 0.14; shares the tower/hyper stack.
- **tower-http 0.7.x** for tracing, timeouts, compression, CORS, request IDs, body limits, static files.
- **sqlx 0.9.x** (transact-rs org; split `runtime-*` and `tls-*` features), **reqwest 0.13.x**.
- All versions are floors or "verify upstream"; pin in lockfiles and re-check before upgrades.

## Non-Negotiable Core Rules

1. **No blocking in async.** File IO, CPU-heavy work, and `sysinfo`-style probes go to `spawn_blocking` or a dedicated runtime. Never hold a `std::sync::Mutex` guard across `.await`.
2. **Every task is owned.** Spawned work is tracked by a `JoinSet`/`TaskTracker`, has error handling, and is cancelled on shutdown. Fire-and-forget is a leak with extra steps.
3. **Cancellation is a feature, not an accident.** Any future can be dropped inside `select!`/`timeout`; make handlers cancel-safe or run them to completion in a task you can await.
4. **Bound everything.** Body size, upload size, connections per pool, in-flight requests, concurrency, queue depth, and total timeout. Unbounded = outage.
5. **Timeouts at the boundary.** Client calls, DB queries, and upstream services each need an explicit deadline; layer-level timeouts are defense in depth, not a substitute.
6. **Graceful shutdown drains.** Stop accepting, then drain with a deadline, close pools, flush telemetry. See `./references/01-tokio-tower.md`.
7. **Errors map to responses once.** One `AppError` + `IntoResponse`; no ad-hoc status codes scattered in handlers.
8. **No framework types in the domain.** Services accept plain data and return domain errors; axum/tonic live at the edge.

## Decision Tables

### Framework

| Need | Default | Switch when |
|---|---|---|
| HTTP API | axum 0.8 | team/legacy on actix-web 4 |
| gRPC | tonic 0.14 | — |
| HTTP + gRPC on one port | axum + tonic (shared tower/hyper) | separate listeners for isolation |
| WebSocket | axum `WebSocketUpgrade` | actor model -> actix |
| Static files | tower-http `ServeDir` | CDN/object store |

### Runtime Shape

| Workload | Runtime |
|---|---|
| HTTP/gRPC service | `#[tokio::main]` multi-thread |
| CLI/tooling | current-thread + `block_on` |
| Mixed CPU bursts | multi-thread + `spawn_blocking` for the bursts |

The CPU-parallel side (rayon, atomics/memory ordering, SIMD, benchmarking) is covered by `skill senior-rust-parallelism; this pack covers the async/runtime seam.
| Strict latency | dedicated runtime per core class; avoid one giant pool |

### Middleware Order (outer -> inner)

`RequestId -> Trace -> CatchPanic -> Timeout -> ConcurrencyLimit -> LoadShed -> Compression -> BodyLimit -> handler`

- `route_layer` only runs on matched routes (good for auth); `layer` wraps everything including 404s.
- Order is request-in, response-out reversed; put cheap rejections early, body work late.

### Data Access

| Case | Use |
|---|---|
| SQL-first, compile-checked | sqlx 0.9 `query!`/`query_as!` |
| Typed query builder | diesel 2.4 + diesel-async 0.10 |
| Entity modeling | sea-orm 2.0 |
| Raw Postgres | tokio-postgres 0.7 |

## Reference Index

| File | Scope | Load when |
|---|---|---|
| `./references/01-tokio-tower.md` | Tokio runtime tuning, tasks, `JoinSet`/`TaskTracker`, cancellation, channels, `select!`, backpressure, tower `Service`/`Layer`, tower-http stack, graceful shutdown, observability hooks | Writing async runtime code, debugging hangs/hangs-on-shutdown, designing middleware, wiring drain |
| `./references/02-axum-tonic-sqlx.md` | axum routers/extractors/state/errors/streaming, tonic services/interceptors, sqlx pools/transactions/migrations/offline, reqwest clients, retries, timeouts, testing | Building/reviewing HTTP or gRPC endpoints, DB access, client calls, integration tests |

## Load Order

- Runtime/concurrency/middleware: `./references/01-tokio-tower.md`.
- HTTP/gRPC endpoints, DB, clients: `./references/02-axum-tonic-sqlx.md`.
- Shutdown/observability: `01`; schema/migrations: `02`.
- Load only what the task needs.

## Review Workflow

1. Classify the service: request/response, streaming, worker, or mixed.
2. Fix the runtime shape and task ownership.
3. Define state, errors, and middleware order.
4. Add timeouts, limits, and pools with numbers derived from budgets.
5. Implement shutdown and readiness.
6. Test cancellation, timeouts, and drain with `tower::ServiceExt::oneshot`.
7. Instrument before load testing.

## Port

- **Port id** — `skill://senior/rust-async-web` (version in `metadata.port-version`, currently `1.0.0`).
- **Kind** — read-only reference pack; no side effects, no tools required.
- **Entrypoint** — this `SKILL.md`; depth lives in `references/`.
- **Load modes**
  1. Installed agent: `skill({ name: "rust-async-web" })`; Claude Code reads `<skills-dir>/rust-async-web/SKILL.md`.
  2. Orchestrator: read `SKILL.md`, then load only the needed references.
  3. Not installed: degrade gracefully; never block on the pack.
- **Consumer contract** — `metadata.consumers` lists the agents that may load it; consumers reference it as `load skill senior-rust-async-web (optional)`.
- **Stability** — `stable`; breaking changes bump `port-version` major.

## Contract

- References numbered `01`-`02`, mutually consistent, cross-linked relatively.
- Version claims are floors or "verify upstream"; never invent exact versions.
- Anti-patterns and checklists close every reference; unchecked boxes are review findings.
