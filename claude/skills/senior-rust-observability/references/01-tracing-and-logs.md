# tracing, Structured Logs, and Context

Scope: `tracing` spans/events/fields, `tracing-subscriber` layering, `EnvFilter`, JSON production logs, context propagation, the `tracing-opentelemetry` bridge, sampling, redaction, and shutdown.

## Core model

- **Span**: a unit of work with a name, target, level, and fields; forms a tree; carries context to child spans.
- **Event**: a point-in-time log line, optionally inside a span.
- **Field**: typed key/value attached to a span or event; prefer fields over formatted messages.
- **Instrument**: attaches a span to a future so `.await` points stay in that span.

```rust
use tracing::{info, instrument, warn, Span};

#[instrument(skip(db), fields(user.id = %user_id))]
async fn load_user(db: &PgPool, user_id: i64) -> Result<User, AppError> {
    info!(user.id = user_id, "loading user");
    let user = queries::user_by_id(db, user_id).await?;
    warn!(ms = 12, "cache miss");
    Ok(user)
}
```

## Subscriber construction

```rust
use tracing_subscriber::{layer::SubscriberExt, util::SubscriberInitExt, EnvFilter};

tracing_subscriber::registry()
    .with(EnvFilter::from_default_env()) // RUST_LOG=info,my_crate=debug
    .with(tracing_subscriber::fmt::layer().json().with_current_span(true))
    .init();
```

- `EnvFilter` is the standard knob; default to `info` and allow per-target overrides (`RUST_LOG=warn,api=debug,sqlx=warn`).
- Use `.json()` in production; pretty/compact in dev. JSON keys should be stable for log pipelines.
- `with_current_span(true)` and `with_span_list(true)` duplicate context into every line if your pipeline needs it; otherwise rely on trace/span ids.
- Avoid initializing two global subscribers; tests need `set_default`/scoped subscribers instead of `init`.

### Layered subscriber

```rust
let fmt_layer = tracing_subscriber::fmt::layer()
    .json()
    .with_filter(tracing_subscriber::filter::LevelFilter::INFO);

let otel_layer = tracing_opentelemetry::layer()
    .with_tracer(tracer)
    .with_filter(tracing_subscriber::filter::LevelFilter::INFO);

tracing_subscriber::registry().with(fmt_layer).with(otel_layer).init();
```

- Per-layer filters let you send traces and logs at different levels.
- Console logs can stay at `info` while traces sample at 1-10%.

## Field conventions

| Kind | Convention | Example |
|---|---|---|
| HTTP | `http.request.method`, `http.route`, `http.response.status_code` | follow semconv |
| gRPC | `rpc.system`, `rpc.service`, `rpc.method`, `rpc.grpc.status_code` | follow semconv |
| DB | `db.system`, `db.operation.name`, `db.namespace` | avoid SQL text with values |
| Job | `job.name`, `job.id`, `messaging.destination.name` | stable names |
| Errors | `error.type`, `error.message` (sanitized) | no stack in hot logs |

- Use `%` for `Display`, `?` for `Debug` in field syntax (`user.id = %id`, `err = ?e`).
- Do not embed dynamic values in the span *name* (`span = "GET /users/123"`); use `http.route = "/users/{id}"` and keep the name static.
- Span names should be low-cardinality (`load_user`, `handle_request`, `process_message`).

## Context propagation

- In-process: spans propagate automatically across `.await` when using `.instrument(span)` or `#[instrument]`.
- HTTP: extract `traceparent`/`tracestate` (W3C) at ingress, inject at egress. With OTel, use the propagator configured in the SDK; with `tracing`, the OTel layer handles the bridge.
- gRPC: metadata keys `traceparent`; tonic interceptors can inject/extract.
- Background jobs: store the serialized context with the job and rehydrate as the parent span.
- Never generate a new trace id per hop; a broken chain is a tracing bug.

```rust
use opentelemetry::global;
use opentelemetry::trace::TracerProvider as _;

let tracer = provider.tracer("my-service");
let span = tracer.span_builder("process_job").start(&provider);
```

## tracing-opentelemetry bridge

- `tracing_opentelemetry::layer().with_tracer(tracer)` converts `tracing` spans to OTel spans.
- Set a sampler: `Sampler::ParentBased(Box::new(Sampler::TraceIdRatioBased(0.05)))`.
- Resource: `Resource::builder().with_service_name("api").with_attributes([...]).build()`.
- Field names do not auto-map to semconv perfectly; rename at the span if your backend requires specific keys.
- Version pairing matters: tracing-opentelemetry 0.34 targets OTel 0.33; mismatches fail to compile or silently drop data.

## Sampling

| Sampler | Behavior |
|---|---|
| `AlwaysOn` / `AlwaysOff` | dev / kill switch |
| `TraceIdRatioBased(p)` | uniform head sampling |
| `ParentBased(inner)` | honor upstream decision, sample roots |
| Tail (collector) | keep errors/slow, drop the rest |

```rust
use opentelemetry_sdk::trace::{Sampler, SdkTracerProvider};
let provider = SdkTracerProvider::builder()
    .with_sampler(Sampler::ParentBased(Box::new(Sampler::TraceIdRatioBased(0.1))))
    .with_resource(resource)
    .with_batch_exporter(exporter)
    .build();
```

- Head sampling must be consistent across services via `ParentBased`, or traces become partial at each hop.
- Always sample errors when possible (tail sampling in the collector).
- Keep sampling ratios in config, not code.

## Redaction and safety

- Log field allow-lists for sensitive structs; implement `Debug` manually to redact.
- Never log `Authorization`, `Cookie`, `Set-Cookie`, passwords, tokens, API keys, full request bodies.
- Hash or truncate identifiers if you must correlate (e.g., `user.id_hash`).
- Beware `#[derive(Debug)]` on config/secret structs; it leaks in error logs.
- SQL: log the statement shape, not the bound values.
- PII (email, IP, phone) is regulated; minimize and document retention.

## JSON log shape

```json
{"timestamp":"2026-12-09T10:00:00Z","level":"INFO","target":"api::users",
 "span":{"name":"load_user","user.id":42},"fields":{"message":"loading user"}}
```

- Keep `timestamp`, `level`, `target`, `span`, `fields.message` stable.
- Include `trace_id`/`span_id` if the backend joins logs to traces.
- Avoid deeply nested blobs; flatten access logs into top-level fields.

## Performance

- Span creation is cheap but not free; do not create spans per byte or per element.
- Guard expensive field computations: `if tracing::enabled!(Level::DEBUG) { ... }`.
- JSON serialization dominates log cost; sample or raise the level for high-volume debug logs.
- Tracing subscriber writes can become a bottleneck under extreme load; use a non-blocking writer (`tracing-appender`) with a bounded queue.

```rust
let (non_blocking, guard) = tracing_appender::non_blocking(std::io::stdout());
tracing_subscriber::fmt().json().with_writer(non_blocking).init();
// keep `guard` alive until shutdown to flush
```

## Shutdown

- Drop/flush the non-blocking writer guard.
- Shut down the OTel tracer provider (`provider.shutdown()`) to flush batch spans.
- Flush before process exit, after draining requests.
- In tests, use `InMemorySpanExporter` and assert span structure.

## Testing

- `tracing_subscriber::fmt().with_test_writer()` or a custom in-memory writer.
- `tracing-test`/`test-log` for asserting emitted spans/events.
- Assert on field names and values, not formatted strings.
- For OTel, use `opentelemetry_sdk::trace::InMemorySpanExporter` and assert resource/service name.

## Anti-Patterns

- Formatted log strings (`format!("user {} did {}", ...)`) instead of fields.
- Dynamic span names with ids/paths (cardinality explosion).
- Logging secrets, tokens, or full payloads.
- Two global subscribers initialized; tests break or output duplicates.
- Forgetting `provider.shutdown()` / appender guard, losing the tail.
- Sampling independently per hop without `ParentBased`.
- Logging at `debug` in hot loops without a level guard.
- Using `println!`/`eprintln!` in library code.

## Checklist

- [ ] One span per request/job with stable, low-cardinality fields.
- [ ] `EnvFilter` configured; production output is JSON.
- [ ] W3C context extracted at ingress and injected at egress.
- [ ] Sampling is `ParentBased`; errors/slow traces retained where possible.
- [ ] Secrets/PII redacted at the field level; no derived `Debug` leaks.
- [ ] Non-blocking writer with a bounded queue in high-volume services.
- [ ] Provider and writer flushed on shutdown.
- [ ] Telemetry tested with in-memory exporters.
- [ ] Field names follow semconv; version pinned.
