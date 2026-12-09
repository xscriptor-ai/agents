# OpenTelemetry Metrics, OTLP Pipelines, and Cardinality

Scope: OTel SDK 0.33, OTLP exporter 0.33, the `metrics` facade 0.25, Prometheus scraping, counters/histograms/gauges, resource and semconv, batching, cardinality control, SLO dashboards, and testing telemetry.

## Two viable metric stacks

| Stack | Best for | Trade-off |
|---|---|---|
| `metrics` 0.25 + `metrics-exporter-prometheus` | pull/scrape, simple Rust-first metrics | Prometheus-shaped; separate from OTel traces |
| OTel SDK 0.33 + `opentelemetry-otlp` | unified OTLP traces/metrics/logs | more setup; push or OTLP->Prometheus |

Do not run both for the same signal unless you have a migration reason; it doubles cost and splits dashboards.

## Instrument types

| Instrument | Type | Use |
|---|---|---|
| Counter | monotonic sum | requests, errors, bytes |
| UpDownCounter | sum | in-flight, queue depth |
| Histogram | distribution | latency, payload size |
| Gauge (observable) | last value | pool size, temperature |
| Observable counter | callback sum | bytes from a counter source |

```rust
use opentelemetry::metrics::MeterProvider;
use opentelemetry::{global, KeyValue};

let meter = global::meter("api");
let requests = meter.u64_counter("http.server.requests").build();
let latency = meter.f64_histogram("http.server.request.duration").with_unit("s").build();
let inflight = meter.i64_up_down_counter("http.server.inflight").build();

requests.add(1, &[KeyValue::new("http.route", "/users/{id}"), KeyValue::new("http.response.status_code", 200)]);
latency.record(0.012, &[KeyValue::new("http.route", "/users/{id}")]);
inflight.add(1, &[]);
```

- Names follow semconv (`http.server.request.duration` in seconds, `http.server.requests`).
- Record the route template, not the raw path.
- Histograms: choose buckets around your SLO (e.g., 5 ms .. 5 s); OTel defaults may not fit.

## Resource and SDK setup

```rust
use opentelemetry_sdk::{Resource, metrics::SdkMeterProvider};
use opentelemetry_otlp::WithExportConfig;

let resource = Resource::builder()
    .with_service_name("api")
    .with_attribute(KeyValue::new("deployment.environment.name", "prod"))
    .build();

let exporter = opentelemetry_otlp::MetricExporter::builder()
    .with_tonic()
    .with_endpoint("http://otel-collector:4317")
    .with_timeout(std::time::Duration::from_secs(5))
    .build()?;

let provider = SdkMeterProvider::builder()
    .with_resource(resource)
    .with_periodic_exporter(exporter)
    .build();

global::set_meter_provider(provider.clone());
```

- Set `service.name`, `service.version`, `deployment.environment.name`, and `service.instance.id`.
- Periodic export interval (default ~60 s) vs near-real-time: match the SLO evaluation window.
- Keep exporter endpoints in config; no hardcoded cluster DNS in libraries.
- OTLP over gRPC (4317) or HTTP/protobuf (4318); TLS + auth headers for remote collectors.

## Prometheus scraping with the metrics facade

```rust
use metrics_exporter_prometheus::PrometheusBuilder;

let handle = PrometheusBuilder::new().install_recorder()?;
// serve handle.render() at GET /metrics

metrics::counter!("http_requests_total", "route" => "/users/{id}", "status" => "200").increment(1);
metrics::histogram!("http_request_duration_seconds", "route" => "/users/{id}").record(0.012);
metrics::gauge!("db_pool_in_use").set(7.0);
```

- Serve `/metrics` on an internal port, not the public listener.
- Prometheus naming: `_total` for counters, `_seconds` for durations; keep label sets identical across series.
- `metrics` macros are cheap but label formatting allocates; cache static label arrays where hot.
- Use `metrics::describe_*` once at startup for help text.

### Bridging OTel -> Prometheus

- Recommended: export OTLP to a collector that exposes a Prometheus endpoint (or use the collector's `prometheus` exporter). This keeps one instrumentation source.
- Direct in-process conversion is possible but semconv/name translation is version-sensitive; prefer the collector.

## Cardinality: the budget that decides cost

Every unique label combination is a time series. Cardinality is the dominant cost in Prometheus/OTLP backends.

| Label | Allowed? |
|---|---|
| `http.route` template | yes |
| `http.method` | yes |
| `http.response.status_code` | yes |
| raw `http.target` / URL | no |
| `user.id`, `tenant` (high cardinality) | only if bounded and few |
| `error.message` | no; use `error.type` |
| `trace_id` | never |
| pod name / host | often; cap retention |

Rules:

- Cap the route cardinality: unknown paths collapse to `"_unmatched"`.
- Cap status codes to their class or a known set.
- For per-tenant metrics, aggregate into tiers or emit exemplars instead.
- Audit label cardinality in a staging environment before production.
- Use exemplars to link a histogram bucket to a trace without adding a label.

## RED/USE measurements

| Signal | Instrument |
|---|---|
| Rate | `requests_total` counter |
| Errors | `requests_total{status=~"5.."}` or `errors_total` |
| Duration | `request_duration_seconds` histogram |
| Saturation | `inflight` up-down counter / pool gauge |
| Utilization | CPU/memory from `rust-system-info` pack |
| Queue lag | consumer lag gauge + processed counter |

### SLO recipe

1. Define SLI: e.g. 99% of `GET /users/{id}` under 200 ms.
2. Histogram buckets: `0.05, 0.1, 0.2, 0.5, 1, 2, 5`.
3. Compute ratio `rate(le="0.2")/rate(count)` over a window.
4. Alert on multi-window burn rate (fast + slow), not raw thresholds.
5. Keep the error budget visible on one dashboard.

## Export reliability

- Batch exporters buffer; bound the queue and count drops (`otel_metric_export_dropped`).
- Set exporter timeout below the collection interval; a stuck collector must not stall the app.
- Retry with backoff in the exporter; never block request threads.
- On shutdown, `provider.shutdown()` flushes pending metrics.
- For pull (Prometheus), the scrape itself is the export; protect `/metrics` with network policy.

## Cost control

- Sample traces, not metrics; metrics are already aggregated.
- Reduce label cardinality before reducing sample rate.
- Drop noisy debug logs at the source; use level filters.
- Set retention per signal: traces days, metrics weeks/months, logs days.
- Monitor telemetry volume as a first-class metric.

## Testing telemetry

- OTel: `InMemoryMetricExporter` + `ManualReader` to assert recorded instruments and attributes.
- `metrics`: install a `DebuggingRecorder`/`metrics_util::debugging` recorder and assert snapshots.
- Assert the metric name, type, unit, and label set — not just that something was recorded.
- Test that cardinality stays bounded for pathological inputs (random ids, long paths).
- Verify shutdown flushes (record, shutdown, assert exported).

```rust
use opentelemetry_sdk::metrics::{InMemoryMetricExporter, ManualReader, SdkMeterProvider};

let exporter = InMemoryMetricExporter::default();
let reader = ManualReader::builder().build();
let provider = SdkMeterProvider::builder().with_reader(reader.clone()).with_exporter(exporter.clone()).build();
// record, then collect via reader, assert in exporter.get_finished_metrics()
```

## Anti-Patterns

- Raw URLs, user ids, or error strings as metric labels.
- Histograms with default buckets that cannot measure the SLO.
- Creating instruments per request (should be created once).
- Blocking the request path on export.
- Running OTel metrics and the `metrics` facade for the same signal.
- No resource attributes (`service.name` empty in the backend).
- Alerting on averages instead of percentiles/burn rate.
- Forgetting shutdown flush; missing the last minute of data.

## Checklist

- [ ] One metrics stack chosen (OTel or `metrics`+Prometheus).
- [ ] Resource attributes set (`service.name`, `version`, `environment`, `instance`).
- [ ] Instrument names/units follow semconv; route templates, not raw paths.
- [ ] Histogram buckets tuned to the SLO.
- [ ] Label cardinality audited and capped.
- [ ] Export batched with bounded queue, timeout, and drop counter.
- [ ] `/metrics` internal-only if scraping.
- [ ] Shutdown flushes metrics.
- [ ] SLO burn-rate alerts and dashboards defined.
- [ ] Telemetry tested with in-memory readers/recorders.
