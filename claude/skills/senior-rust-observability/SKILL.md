---
name: senior-rust-observability
description: 'Rust observability pack (2026): tracing 0.1 + tracing-subscriber 0.3,
  tracing-opentelemetry 0.34, OpenTelemetry 0.33/opentelemetry-otlp 0.33, metrics
  0.25, structured logging, correlation IDs, sampling, and cost control. Covers spans/events,
  OTLP export, Prometheus metrics, JSON logs, context propagation, and incident-ready
  instrumentation. Use when instrumenting a Rust service, wiring tracing to a collector,
  or reviewing telemetry quality.'
---

# Rust Observability

Reference pack for production telemetry in Rust: structured logs, spans, traces, metrics, and export. Depth lives in `references/`.

## Baseline (2026)

- **tracing 0.1.44** + **tracing-subscriber 0.3.23**: spans, events, `EnvFilter`, JSON/fmt layers.
- **tracing-opentelemetry 0.34** bridges `tracing` to **opentelemetry 0.33.1**; **opentelemetry-otlp 0.33.1** exports traces/metrics/logs over OTLP. OTLP logs and metrics are stable in this line.
- **metrics 0.25** + an exporter (`metrics-exporter-prometheus`) for pull-based metrics.
- **sentry 0.49** for error tracking where a SaaS is in use.
- Semconv: pin an explicit version and keep logs/traces/metrics aligned; verify the crate's supported semconv before relying on attribute names.

## Non-Negotiable Core Rules

1. **One span per request/job**, with stable fields (`http.method`, `http.route`, `rpc.method`, `job.name`) and a propagated trace context. See `./references/01-tracing-and-logs.md`.
2. **Structured, not formatted.** Log key/values, never string-concatenated context; `event = "..."` names are stable and low-cardinality.
3. **Never log secrets or PII.** Redact headers, tokens, emails, and payload bodies at the field level.
4. **Metrics are bounded.** Labels are from a small fixed set; no user ids, raw paths, or unbounded error strings.
5. **Sample at the edge, not blindly in the middle.** Head sampling at the collector or `tracing-opentelemetry` sampler; keep errors/slow traces via tail sampling where available.
6. **Export must not block the request path.** Use batching exporters and bounded queues; drop with a counter rather than stall.
7. **Shutdown flushes.** Call `provider.shutdown()` (or the runtime equivalent) before exit; otherwise the last spans/metrics are lost.
8. **Instrument before optimizing.** Metrics drive capacity and SLOs; traces explain single requests; logs explain state.

## What to emit

| Signal | Use | Cost |
|---|---|---|
| Metrics (counter/histogram/gauge) | SLOs, capacity, alerts | low cardinality required |
| Traces (spans) | latency breakdown, causality | sampled |
| Logs (structured events) | discrete facts, errors, audit | volume-sensitive |
| Profiles (pprof/flamegraph) | CPU/memory hot paths | on demand |

### RED/USE mapping

| Layer | Metrics |
|---|---|
| Request-driven service | Rate, Errors, Duration (histogram) |
| Resources (pool, queue, runtime) | Utilization, Saturation, Errors |
| Jobs/consumers | lag, processed, failed, retried, duration |

## Decision Tables

### Logging stack

| Need | Use |
|---|---|
| Local dev | `tracing_subscriber::fmt` pretty/compact |
| Production JSON | `fmt::layer().json()` with `flatten_event` and timestamps |
| Env filtering | `EnvFilter` via `RUST_LOG` or `EnvFilter::from_default_env()` |
| OTel logs | `opentelemetry-appender-tracing` (verify version against OTel 0.33) |
| Error tracking | `sentry` (separate from OTel) |

### Metrics backend

| Backend | Exporter |
|---|---|
| Prometheus scrape | `metrics-exporter-prometheus` on `/metrics` |
| OTLP push | `opentelemetry-otlp` metrics pipeline + `metrics` bridge or OTel instruments |
| StatsD | `metrics-exporter-statsd` |

### Sampling

| Situation | Strategy |
|---|---|
| High volume, uniform | head sample (e.g. 1-10%) |
| Keep all errors | always-sample error spans or tail sampling |
| Debug a tenant | dynamic sampler / feature flag |
| Latency SLO | reservoir or tail by duration |

## Reference Index

| File | Scope | Load when |
|---|---|---|
| `./references/01-tracing-and-logs.md` | `tracing` spans/events/fields/instrument, subscriber layering, `EnvFilter`, JSON logs, context propagation, OTel bridge, sampling, redaction, shutdown | Adding logs/spans, wiring a subscriber, correlating requests, securing telemetry |
| `./references/02-opentelemetry-metrics.md` | OTel SDK 0.33/OTLP 0.33 pipelines, metrics 0.25 counters/histograms/gauges, Prometheus scraping, cardinality, SLO dashboards, exporter batching, testing telemetry | Adding metrics, exporting via OTLP/Prometheus, controlling cardinality and cost |

## Load Order

- Spans/logs/traces: `./references/01-tracing-and-logs.md`.
- Metrics/export pipelines: `./references/02-opentelemetry-metrics.md`.
- Cross-cutting concerns (SLOs, cost): both, then the `observability` pack.
- Load only what the task needs.

## Review Workflow

1. Define the signals and their questions (SLO, debugging, audit).
2. Instrument the edge (request/job span) with stable fields.
3. Add metrics with bounded labels and correct types.
4. Add structured logs at state transitions and errors only.
5. Configure sampling, export batching, and shutdown flush.
6. Verify redaction and cardinality.
7. Test with an in-memory exporter before shipping.

## Port

- **Port id** — `skill://senior/rust-observability` (version in `metadata.port-version`, currently `1.0.0`).
- **Kind** — read-only reference pack; no side effects, no tools required.
- **Entrypoint** — this `SKILL.md`; depth lives in `references/`.
- **Load modes** 1. `skill({ name: "rust-observability" })`; Claude Code reads `<skills-dir>/rust-observability/SKILL.md`. 2. Orchestrator: read `SKILL.md` then needed refs. 3. Not installed: degrade gracefully.
- **Consumer contract** — `metadata.consumers` lists allowed agents; reference as `load skill senior-rust-observability (optional)`.
- **Stability** — `stable`; breaking changes bump `port-version` major.

## Contract

- References numbered `01`-`02`, consistent and cross-linked.
- Version claims are floors or "verify upstream"; never invent exact versions.
- Anti-patterns and checklists close every reference.
