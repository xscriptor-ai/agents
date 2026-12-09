# serde, Row Formats, Databases, and File I/O

Scope: serde derive patterns, JSON/CSV, schema and type mapping, validation, error handling, sqlx row mapping, and the basics of reading/writing Arrow and Parquet. Columnar analytics lives in `./02-columnar-arrow-polars.md`.

## serde design

- Derive `Serialize`/`Deserialize` on boundary DTOs; keep domain types separate if their invariants differ.
- `#[serde(rename_all = "camelCase")]` for JSON APIs; snake_case for internal/CSV unless a spec says otherwise.
- `#[serde(deny_unknown_fields)]` for strict external input; omit it for forward-compatible consumers.
- `#[serde(default)]` + `#[serde(skip_serializing_if = "Option::is_none")]` for sparse, evolving payloads.
- `#[serde(rename = "...")]` + `#[serde(alias = "...")]` for legacy/renamed fields.
- Internally tagged enums `#[serde(tag = "type", rename_all = "snake_case")]` for event streams; avoid `untagged` (slow, poor errors) except at true boundaries.

```rust
#[derive(Debug, serde::Deserialize, serde::Serialize)]
#[serde(rename_all = "camelCase", deny_unknown_fields)]
struct Order {
    id: u64,
    customer_id: u64,
    #[serde(default)]
    note: Option<String>,
    total_cents: i64,
}
```

- Validate in `TryFrom<Dto>` (amounts non-negative, ids non-zero), not in `Deserialize` unless the type is a newtype whose only job is validation.
- Use newtypes (`struct Email(String)`) with a validating `Deserialize` for values that must never be invalid in memory.

## JSON

- `serde_json` is the baseline; `simd-json`/`sonic-rs` speed up hot paths (verify compatibility/versions upstream).
- `serde_json::Value` is for unknown/polymorphic data only; convert to typed structs at the edge.
- Number precision: JSON numbers map to `i64`/`f64`; large ids beyond 2^53 lose precision in JS consumers — serialize as strings if the client is JS.
- `#[serde(flatten)]` composes but breaks `deny_unknown_fields` and can be quadratic; use sparingly.
- Line-delimited JSON (`serde_json::Deserializer::from_reader(...).into_iter::<T>()`) for streams; one object per line.
- Control errors with `serde_path_to_error` to report which field failed.

```rust
let de = serde_json::Deserializer::from_reader(file);
for item in de.into_iter::<Order>() {
    let order = item?;
    // process
}
```

## CSV

- `csv` crate: `ReaderBuilder::new().has_headers(true).from_reader(r)`, then `deserialize::<T>()` into a typed struct.
- CSV has no types/nulls: numbers and booleans are strings until parsed; empty string vs null is convention, decide it explicitly.
- `serde(rename)` maps headers; `#[serde(default)]` handles missing columns.
- Writers: `WriterBuilder`, `serialize` per row; set `flexible(true)` only when you accept ragged rows.
- Large files: read record-by-record or in batches; never `read_to_string` a multi-GB CSV.
- Quoting/encoding: UTF-8 assumption is unsafe; detect BOM and reject invalid UTF-8 with a clear error.

```rust
let mut rdr = csv::Reader::from_path("orders.csv")?;
for row in rdr.deserialize::<Order>() {
    let order = row?;
}
```

## Type mapping across layers

| Concept | JSON | CSV | Arrow | SQL |
|---|---|---|---|---|
| integer | number | string | Int64/Int32 | BIGINT/INT |
| float | number | string | Float64 | DOUBLE |
| decimal/money | string or number | string | Decimal128 | NUMERIC |
| bool | bool | string | Boolean | BOOLEAN |
| timestamp | RFC 3339 string | string | Timestamp(unit, tz) | TIMESTAMP |
| date | `YYYY-MM-DD` | string | Date32 | DATE |
| null | `null` | empty/convention | null bitmap | NULL |
| nested | object/array | not supported | List/Struct | JSON/array |

- Money: use integer cents or `rust_decimal`/`Decimal128`; never `f64` for currency.
- Timestamps: store UTC; attach timezone at presentation. `chrono`/`time` serializers must be explicit (`#[serde(with = "...")]`).
- IDs: `u64` in Rust, but document JS-client precision limits.

## Validation and errors

- Parse, then validate: schema (types) -> semantic (ranges, uniqueness) -> referential (FK exists).
- Collect all row errors for batch jobs with row numbers; fail the batch, not the process.
- Use `thiserror` for domain errors with context (`row`, `column`, `value`); `anyhow` at the binary boundary.
- For streaming ingest, write to a temp/staging location and atomically promote on success.
- Idempotency: dedupe on a natural key or an idempotency token; retries must not double-write.

```rust
#[derive(thiserror::Error, Debug)]
enum IngestError {
    #[error("row {row}: column {column}: {source}")]
    Parse { row: usize, column: String, #[source] source: Box<dyn std::error::Error + Send + Sync> },
    #[error("row {row}: {field} out of range: {value}")]
    Range { row: usize, field: &'static str, value: String },
}
```

## sqlx row mapping

```rust
#[derive(sqlx::FromRow)]
struct UserRow {
    id: i64,
    #[sqlx(rename = "email_address")]
    email: String,
    created_at: chrono::DateTime<chrono::Utc>,
}

let rows = sqlx::query_as::<_, UserRow>(
    "SELECT id, email_address, created_at FROM users WHERE active = $1")
    .bind(true).fetch_all(&pool).await?;
```

- Prefer explicit column lists; `SELECT *` breaks on schema changes and positional assumptions.
- `Option<T>` for nullable columns; match the DB nullability exactly.
- Type compatibility is strict (`i32` vs `i64`, `TEXT` vs `VARCHAR`); cast in SQL when needed.
- Batch inserts: `INSERT ... VALUES ($1,$2),...` or `COPY` (Postgres) for volume; avoid N round trips.
- Transactions for multi-statement invariants; keep them short.

## Arrow and Parquet I/O basics

```rust
use arrow::csv::ReaderBuilder;
use parquet::arrow::arrow_reader::ParquetRecordBatchReaderBuilder;

let file = std::fs::File::open("data.parquet")?;
let builder = ParquetRecordBatchReaderBuilder::try_new(file)?;
let schema = builder.schema().clone();
let reader = builder.with_batch_size(8192).build()?;
for batch in reader {
    let batch = batch?;
    // process Arrow RecordBatch
}
```

- Parquet is self-describing (schema embedded); read the schema first and compare to expectations.
- Batch size (e.g., 4096-65536 rows) trades memory for per-batch overhead; tune to your transform.
- `serde_arrow` converts `Vec<T>` <-> Arrow arrays/record batches when you want typed structs without hand-writing builders.
- Arrow IPC (`arrow::ipc::writer`) for fast in-process/IPC exchange; Parquet for durable storage and compression.
- Compression: Parquet `zstd` is a good default; `snappy` for speed; column encoding matters more than the codec for many workloads.

## Schema evolution

- Additive changes are safe: new nullable columns, new enum variants behind a default.
- Renames/removals require a migration and a compatibility window; readers must tolerate unknown fields (`deny_unknown_fields` off) or version the schema.
- Parquet files are immutable; evolve by writing new files with the new schema and merging on read.
- Version API payloads explicitly; keep an `api_version` field for breaking changes.
- Document the nullability and units of every column in a schema doc or code comments.

## Anti-Patterns

- `serde_json::Value` flowing through domain logic.
- `f64` for money or `i64` ids sent to JS without a precision plan.
- Assuming CSV types/nulls or UTF-8 without checks.
- `read_to_string`/`collect::<Vec<_>>` on multi-GB inputs.
- `SELECT *` + positional `FromRow`.
- Timestamps without unit/timezone.
- Partial writes on ingest failure (no staging/atomic promote).
- Batch inserts one row per round trip.

## Checklist

- [ ] Boundary DTOs are typed; `Value`/strings stop at the edge.
- [ ] Nullability and units documented per field.
- [ ] Strict vs forward-compatible serde chosen deliberately.
- [ ] CSV/JSON number and timestamp conventions fixed and tested.
- [ ] Validation errors carry row/column context; batch fails cleanly.
- [ ] sqlx columns explicit; nullability matches the DB.
- [ ] Parquet read with schema check and tuned batch size.
- [ ] Ingest is staged/atomic and idempotent.
- [ ] Schema evolution plan documented.
