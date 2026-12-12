# Code Reading Strategy

The goal of reading code for documentation is not to understand everything. It is to collect the smallest set of verified facts that supports the document a reader needs. This reference gives a repeatable reading order and stopping rules.

## Start at the boundary

Read what the outside world can touch before reading implementations.

| Boundary | Files to read | Facts to capture |
|---|---|---|
| Package | `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, manifests | Name, version, entry points, exports, runtime floor |
| Public API | Index files, re-exports, route table, IDL, OpenAPI | Exported names, signatures, paths, auth |
| CLI | Argument parser, command tree, help text | Subcommands, flags, defaults, exit codes |
| Configuration | Config loader, env reads, schema, docs | Keys, types, defaults, precedence, required |
| Data | Schema, migrations, models | Entities, constraints, relationships, lifecycle |
| Errors | Error types, status mapping, error codes | Code, condition, retryability, user action |

Write the boundary list down. Everything else in the codebase is candidate implementation detail until a boundary fact requires it.

## Build a symbol map

A symbol map is a flat inventory of the names the documentation will use. Keep it short.

```text
entry:      cmd/serve/main.go:main
routes:     internal/http/routes.go:Register
core:       internal/orders/service.go:Service.Settle
types:      internal/orders/types.go:Order, Settlement
config:     internal/config/config.go:Load
errors:     internal/orders/errors.go (ErrConflict, ErrNotFound)
jobs:       internal/workers/settle_worker.go:Run
migrations: migrations/0007_add_settlement.sql
```

For each symbol, note:

- Kind: entry point, exported API, internal service, type, config, error, job.
- Stability: public, internal, deprecated.
- Anchor: `path:line` or `path:Symbol`.
- One-line contract: what a caller can rely on.

If a symbol cannot get a one-line contract, you have not read enough or it should not be documented.

## Trace one flow end to end

Pick the primary use case, not a corner case. Trace it from boundary to effect and record every decision point.

1. Input validation: what is accepted, rejected, normalized.
2. Authorization: who may call it, and what is checked.
3. State reads: which stores are consulted, in what order.
4. Business rules: branches that change the outcome.
5. Side effects: writes, events, calls, logs, metrics.
6. Transaction or lock boundaries: what is atomic, what can interleave.
7. Response or exit: output shape, status, error mapping.
8. Retry and timeout behavior.

Record the flow as a numbered list with anchors. This list becomes the skeleton of the how-to or the architecture note.

## Read failures deliberately

Most undocumented behavior lives in the failure paths.

- Grep for error types, `raise`, `return Err`, status codes, and retry helpers.
- Read validation and guard clauses. They define the real contract more often than the happy path.
- Read timeouts, cancellations, and cleanup. They define what users see under load.
- Read fallbacks and feature flags. They explain environments that differ.
- Read the tests for error cases; they often encode the intended message and status.

For every failure, capture: condition, error code or class, message, side effects, retryable, and the user action. This table is the error catalog.

## Read tests as contracts

Tests are the closest thing to executable documentation. Read them in this order:

1. Setup and fixtures: what state the test assumes.
2. Inputs: valid, boundary, invalid.
3. Assertions: what is guaranteed.
4. Mocks and fakes: what external behavior is assumed.
5. Error tests: the intended failure contract.

Prefer test examples over invented examples. If a test asserts an output shape, use that shape in the reference. If tests contradict the code, report the contradiction; do not choose silently.

## Use history only for rationale

`git log`, blame, and pull requests explain why, not what.

```bash
git log --oneline --follow -- path/to/file.go
git blame -L 40,80 path/to/file.go
git log --merges --oneline -- path/to/module
```

Look for: the commit that introduced the constraint, the incident that forced the retry, the PR that rejected an alternative. Quote the decision, not the diff. If history is missing, record the rationale as unknown instead of inventing one.

## Read operations for runtime assumptions

Documentation that ignores deployment is wrong in production.

- Compose files, manifests, and CI reveal runtime dependencies and versions.
- Health checks and probes state what "ready" means.
- Resource limits and autoscaling state the operating envelope.
- Jobs and queues state delivery guarantees and retry policy.
- Dashboards and alerts state which failures are considered abnormal.

Capture environment-specific behavior explicitly. "Works locally" is not a contract.

## Timeboxing and stopping rules

Set a reading budget per document: for a single API page, minutes; for an architecture note, one focused session.

Stop reading when all of these are true:

- The boundary list is complete for the target surface.
- Each public symbol has a one-line contract and an anchor.
- The primary flow and its failure paths are traced.
- Configuration and errors are captured.
- Tests supply at least one verified example.

Stop earlier if the next file cannot change a sentence in the document. Continue if a claim still has no grade above E4.

## Anti-patterns

- **Reading top to bottom.** You will spend the budget on helpers and never reach the boundary.
- **Documenting from memory.** Re-open the file before writing the claim.
- **Trusting names.** `process()` may validate; read it.
- **Skipping tests.** They are the cheapest source of verified examples.
- **Skipping failures.** They are the most valuable undocumented facts.
- **Reading everything.** Depth without a target produces notes, not documentation.
