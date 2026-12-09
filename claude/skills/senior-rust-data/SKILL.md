---
name: senior-rust-data
description: 'Rust data engineering pack (2026): serde 1.0, arrow 60, parquet 60,
  polars 0.55, datafusion 56, sqlx 0.9, duckdb, and serde_arrow. Covers typed schemas
  across JSON/CSV/Arrow/Parquet, columnar layout, lazy vs eager execution, query planning,
  streaming, zero-copy, and data validation. Use when building ETL, analytics, dataframes,
  or any Rust code that moves tabular data between systems.'
---

# Rust Data Engineering

Reference pack for moving and processing tabular data in Rust: serialization, columnar formats, dataframes, query engines, and databases. Depth lives in `references/`.

## Baseline (2026)

- **serde 1.0.230**, **serde_json 1.0.157**, **csv 1.3** for row formats.
- **arrow 60.2** and **parquet 60.2** (keep them on the same release line), **serde_arrow 0.15** to bridge serde structs and Arrow.
- **polars 0.55** (eager + lazy), **datafusion 56** (SQL/DataFrame over Arrow), **duckdb 1.20001** (embedded OLAP).
- **sqlx 0.9** for transactional access; `tokio-postgres`/`rusqlite` for direct drivers.
- Version lines move fast; keep arrow/parquet/polars/datafusion aligned and verify compatibility before upgrading one in isolation.

## Non-Negotiable Core Rules

1. **Schema first.** Define the schema (types, nullability, units) before the pipeline; validate at every boundary. Row formats (JSON/CSV) have weak types — parse into typed structs immediately.
2. **Columnar for analytics.** Use Arrow/Parquet for scans, aggregations, and interchange; row formats for records and APIs.
3. **Lazy before eager** in Polars/DataFusion: build a plan, push down filters/projections, inspect the plan, then collect. See `./references/02-columnar-arrow-polars.md`.
4. **Stream, do not slurp.** Chunk large files (`ParquetRecordBatchReader`, `LazyFrame::collect` with streaming, `csv` reader). A 10 GB file must not become 10 GB of RAM.
5. **Same Arrow version everywhere.** `arrow`, `parquet`, `polars`, `datafusion`, `serde_arrow` must agree; a mismatch is a compile error or a silent layout bug.
6. **Nullability is a type.** Decide `Option<T>` vs `T` per column and keep it consistent across layers; Arrow has a real null bitmap.
7. **Timestamps need a unit and timezone.** Use `timestamp(unit, tz)` explicitly; never assume seconds or local time.
8. **Validate before load.** Check row counts, schema, ranges, and uniqueness; reject bad batches explicitly rather than writing corrupt data.

## Decision Tables

### Format

| Format | Use | Avoid |
|---|---|---|
| JSON | APIs, config, small records | large analytical scans |
| CSV | human interchange, legacy | nested data, strict types |
| Arrow IPC | in-process/columnar IPC | long-term storage |
| Parquet | storage, analytics | tiny files, transactional updates |
| Avro | schema evolution, Kafka | pure-Rust analytics (tooling thinner) |
| Database | OLTP, transactions | bulk analytics without a warehouse |

### Engine

| Need | Use |
|---|---|
| Dataframes, local analytics | Polars 0.55 |
| SQL over files/Arrow, extensible | DataFusion 56 |
| Embedded OLAP, single process | DuckDB |
| Transactional app data | sqlx 0.9 |
| Columnar interchange | Arrow 60 / Parquet 60 |

### Polars eager vs lazy

| Situation | Mode |
|---|---|
| One-pass transform on small data | eager |
| Filters/joins/aggregations over files | lazy + query plan |
| Streaming larger-than-memory | lazy + streaming engine |
| Debugging a plan | `explain()` |

## Reference Index

| File | Scope | Load when |
|---|---|---|
| `./references/01-serde-and-storage.md` | serde patterns, JSON/CSV, schema/type mapping, validation, error handling, sqlx row mapping, Arrow/Parquet I/O basics, schema evolution, encoding pitfalls | Moving records between formats/APIs, defining types, reading/writing files, mapping DB rows |
| `./references/02-columnar-arrow-polars.md` | Arrow memory model, record batches, Parquet readers/writers, Polars lazy/eager/streaming, DataFusion plans, DuckDB, zero-copy, predicate/projection pushdown, benchmarks | Building analytics, choosing engines, optimizing scans, chaining Arrow/Polars/DataFusion |

## Load Order

- Record formats/DB/serde: `./references/01-serde-and-storage.md`.
- Arrow/Parquet/Polars/DataFusion/DuckDB: `./references/02-columnar-arrow-polars.md`.
- Cross-cutting (schema, testing): both.
- Load only what the task needs.

## Review Workflow

1. Define the schema and nullability; pick the storage format.
2. Implement typed parsing at ingress; validate and reject early.
3. Choose row vs columnar processing and the engine.
4. Build a lazy plan; check pushdown and memory.
5. Stream large inputs; bound batch sizes.
6. Test with fixture files and property tests for round-trips.
7. Benchmark against a representative dataset before tuning.

## Port

- **Port id** — `skill://senior/rust-data` (version in `metadata.port-version`, currently `1.0.0`).
- **Kind** — read-only reference pack; no side effects, no tools required.
- **Entrypoint** — this `SKILL.md`; depth lives in `references/`.
- **Load modes** 1. `skill({ name: "rust-data" })`; Claude Code reads `<skills-dir>/rust-data/SKILL.md`. 2. Orchestrator: read `SKILL.md` then needed refs. 3. Not installed: degrade gracefully.
- **Consumer contract** — `metadata.consumers` lists allowed agents; reference as `load skill senior-rust-data (optional)`.
- **Stability** — `stable`; breaking changes bump `port-version` major.

## Contract

- References numbered `01`-`02`, consistent and cross-linked.
- Version claims are floors or "verify upstream"; never invent exact versions.
- Anti-patterns and checklists close every reference.
