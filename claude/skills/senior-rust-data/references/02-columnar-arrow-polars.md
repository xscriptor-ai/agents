# Arrow, Parquet, Polars, DataFusion, and DuckDB

Scope: the Arrow memory model, record batches, Parquet read/write and tuning, Polars eager/lazy/streaming, DataFusion SQL/DataFrame plans, DuckDB, zero-copy and pushdown, and benchmarking. Row formats and serde live in `./01-serde-and-storage.md`.

## Arrow memory model

- Columnar: each column is a contiguous buffer plus a validity (null) bitmap; fixed-width values in one buffer, variable-width (strings) in offsets + data buffers.
- `RecordBatch`: a schema + a set of equal-length `Array`s; the unit of chunked processing.
- `Schema`: field names, data types, nullability, metadata.
- Zero-copy: slicing/`RecordBatch` views share buffers; avoid copying across crates by passing Arrow arrays.
- `ArrayRef`/`Arc<dyn Array>` enables sharing across threads without deep copies.

| Type | Notes |
|---|---|
| `Int8..Int64`, `UInt*`, `Float32/64` | fixed width |
| `Decimal128/256` | money/finance; specify precision/scale |
| `Utf8`/`LargeUtf8` | variable width; `Large` for >2 GiB columns |
| `Boolean` | bit-packed |
| `Date32/Date64`, `Timestamp(unit, tz)`, `Time32/64`, `Duration` | always specify unit/tz |
| `List`, `Struct`, `Map`, `Union` | nested; struct-of-arrays |
| `Dictionary` | low-cardinality strings; encode once |

Rules:

- Keep `arrow` and `parquet` on the same minor (both 60.x) — the `parquet` crate re-exports/relies on Arrow types.
- Choose `Utf8` vs `LargeUtf8` deliberately; default `Utf8` is fine under 2 GiB.
- Nullability in the Arrow schema must match your data contract; do not claim non-null then write nulls.

## Parquet

Parquet is columnar, compressed, chunked (row groups + pages), with an embedded schema and per-column statistics used for predicate pushdown.

```rust
use parquet::arrow::ArrowWriter;
use parquet::file::properties::WriterProperties;

let props = WriterProperties::builder()
    .set_compression(parquet::basic::Compression::ZSTD(Default::default()))
    .set_max_row_group_size(128 * 1024)
    .build();
let file = std::fs::File::create("out.parquet")?;
let mut writer = ArrowWriter::try_new(file, schema.clone(), Some(props))?;
for batch in batches { writer.write(&batch)?; }
writer.close()?;
```

Tuning:

- Row group size ~128 MB uncompressed is a common default; smaller groups -> more overhead, larger -> less pruning.
- Compression: `zstd` (ratio) vs `snappy` (speed); benchmark your columns.
- Sort/cluster on the columns you filter by so statistics prune row groups.
- Avoid many tiny files; compact into reasonably sized files (e.g., 128-512 MB).
- Predicate pushdown via `RowSelection`/`ProjectionMask` to read only needed columns/rows.
- `ParquetRecordBatchReaderBuilder::with_batch_size` controls memory; process batches, do not collect all.

## Polars 0.55

```rust
use polars::prelude::*;

let lf = LazyFrame::scan_parquet("data/*.parquet", ScanArgsParquet::default())?
    .filter(col("status").eq(lit("paid")))
    .group_by([col("customer_id")])
    .agg([col("total_cents").sum().alias("revenue")])
    .sort("revenue", SortOptions::default().with_order_descending(true));

let df = lf.collect()?;
```

- **Lazy** builds a plan; **eager** executes immediately. Prefer lazy for anything beyond a single small transform.
- `explain()` (and `explain(true)` for the optimized plan) to verify predicate/projection pushdown.
- Scan functions (`scan_parquet`, `scan_csv`, `scan_ipc`) enable pushdown; `read_*` loads eagerly.
- Streaming: use the streaming engine / `collect` with the streaming profile for larger-than-memory data (API names shift across versions — check docs for 0.55).
- Expressions are composable; avoid Python-style row loops. `when/then/otherwise` for conditionals.
- Dtypes: `Int64`, `Float64`, `Utf8`/`Categorical`, `Datetime(unit, tz)`, `Decimal`; cast explicitly.
- Null handling: `fill_null`, `drop_nulls`, `is_null`; null propagation is intentional.
- Joins: `join(other, [keys], [keys], JoinArgs::new(JoinType::Left))`; watch cardinality (many-to-many explodes).
- Use `LazyFrame::sink_parquet` for out-of-core writes where available.

Polars vs pandas mindset:

| pandas | Polars |
|---|---|
| index | no index; add a column |
| in-place mutation | expressions return new columns |
| `apply`/row loops | vectorized expressions |
| eager default | lazy recommended |
| `NaN`/`None` conflated | null vs NaN distinct |

## DataFusion 56

```rust
use datafusion::prelude::*;

let ctx = SessionContext::new();
ctx.register_parquet("orders", "data/orders", ParquetReadOptions::default()).await?;
let df = ctx.sql("SELECT customer_id, sum(total_cents) AS revenue
                  FROM orders WHERE status = 'paid'
                  GROUP BY customer_id ORDER BY revenue DESC").await?;
df.show().await?;
```

- SQL + DataFrame API over Arrow; extensible with custom table providers, UDFs, and optimizers.
- `SessionContext` (or `SessionState`) holds config: batch size, target partitions, memory pool, parallelism.
- DataFusion/Polars own their thread pools; do not wrap them in an outer rayon pool. For hand-written per-row kernels, load `skill rust-parallelism`.
- Plans go through logical -> optimized -> physical; `df.explain(false, false)` to inspect.
- Pushdown works for Parquet/CSV scans when filters are expressible; verify with explain.
- Good for SQL-over-files, federated queries, and building a query layer without a warehouse.
- Memory: configure a `MemoryPool` and `target_partitions`; unbounded sorts/joins can OOM.

## DuckDB

- Embedded OLAP engine (C++) with an Arrow-compatible Rust binding; excellent for local analytics over Parquet/CSV.
- SQL-first; can query Parquet/CSV directly (`SELECT * FROM 'data/*.parquet'`).
- Great for ad-hoc/EDA and medium data on one machine; not a multi-node warehouse.
- Use when you want SQL semantics and fast scans without running DataFusion in-process code.
- Watch the version mapping (crate `duckdb` tracks DuckDB releases); verify the bundled engine version.

## Choosing an engine

| Criterion | Polars | DataFusion | DuckDB |
|---|---|---|---|
| Primary interface | DataFrame expressions | SQL + DataFrame | SQL |
| Embedded | yes | yes | yes |
| Extensibility | good | excellent (providers/UDFs) | good (extensions) |
| Streaming | yes | yes (partitions) | yes |
| Best for | Rust-native pipelines | query layers/federation | local OLAP/EDA |
| Ecosystem | Arrow-native | Arrow-native | Arrow interop |

- Do not run two engines for one job unless composing deliberately (e.g., DataFusion for federation, Polars for a final transform) — conversion costs add up.
- Prefer one engine per pipeline stage with Arrow as the interchange format.

## Zero-copy and conversion

- Arrow arrays can be shared across Polars/DataFusion/DuckDB via the Arrow C data interface (`arrow::ffi`) — verify the exact API for your versions.
- Avoid `Vec<Struct>` -> Arrow -> `Vec<Struct>` round trips; keep data columnar once ingested.
- `serde_arrow` for typed struct <-> Arrow when you must cross a serde boundary.
- Casting is a copy; plan dtypes up front to avoid repeated casts.

## Predicate and projection pushdown

- Filter early, select only needed columns, and cluster/sort files by filter keys.
- Parquet statistics + row-group pruning are only as good as the sort order and group size.
- Partition directories (`year=2026/month=12/`) let engines skip files; keep partition columns out of the data where the engine expects.
- Verify with `explain()`: if a filter appears after the scan, pushdown failed.

## Testing and benchmarking

- Golden files: small Parquet/CSV fixtures with known outputs; assert row counts and aggregates.
- Property tests: round-trip `DataFrame -> Parquet -> DataFrame` preserves schema and values.
- Schema tests: assert Arrow schema (names, types, nullability) explicitly.
- Benchmarks with `criterion` on representative data; measure scan, filter, join, and full pipeline separately.
- Track peak memory (e.g., `/usr/bin/time -v`) — analytics failures are usually memory, not CPU.
- Compare against a baseline engine before claiming a speedup.

## Anti-Patterns

- Mixing Arrow major versions across crates (arrow/parquet/polars/datafusion).
- Using `read_*` (eager) when `scan_*` (lazy) would push down filters.
- Collecting all record batches into one `Vec` before processing.
- Row-by-row loops instead of vectorized expressions.
- Money as `f64`; timestamps without timezone.
- Many tiny Parquet files; no sort order for filter columns.
- Unbounded sorts/joins in DataFusion without a memory pool.
- Converting columns repeatedly across engines.

## Checklist

- [ ] arrow/parquet/polars/datafusion versions aligned and compatible.
- [ ] Schema (types, nullability, units) defined and asserted.
- [ ] Parquet writer tuned (compression, row group, sort by filter key).
- [ ] Readers stream batches with a bounded batch size.
- [ ] Lazy plans inspected with `explain`; pushdown verified.
- [ ] Large jobs use streaming/out-of-core paths.
- [ ] Money/timestamps use decimal/tz-aware types.
- [ ] Memory pool/partitions configured for DataFusion; memory tracked.
- [ ] Golden-file + round-trip + schema tests.
- [ ] Benchmarks on representative data, not toy inputs.
