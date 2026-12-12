# Extracting Contracts and Reference from Source

Reference documentation states exact facts: names, types, defaults, errors, limits, and examples. The code already contains those facts. This reference explains how to extract them faithfully and what to generate instead of hand-writing.

## Find the contract boundary

Not every public-looking name is a contract. Classify before documenting.

| Signal | Contract | Evidence |
|---|---|---|
| Exported from package root or documented module | Likely public | Manifest, `__all__`, `pub use`, index file |
| Reachable from a route, CLI, or event | Public surface | Route table, parser, consumer registration |
| Referenced in tests outside the package | Public behavior | Test imports |
| Marked internal or under a private path | Internal | Naming, module visibility |
| Deprecated with a warning | Public but transitional | Deprecation macro, annotation, changelog |

Document contracts. Mention internals only when they leak into observable behavior: error messages, logs, performance limits, data layout.

## Functions and methods

Extract in this order:

1. Signature: name, parameters, order, keyword-only or positional-only, defaults.
2. Types: parameter and return types, including nullability and generics.
3. Units and ranges: milliseconds, bytes, currency, allowed values.
4. Errors: exceptions, error types, conditions.
5. Side effects: I/O, mutation, network, logging, locks, metrics.
6. Concurrency: thread safety, reentrancy, ordering guarantees.
7. Stability: public, experimental, deprecated.

Reference shape:

```markdown
### `settle_invoice(invoice_id, *, idempotency_key)`

Settles an open invoice exactly once.

- `invoice_id` (str, required): Open invoice identifier.
- `idempotency_key` (str, required): Reuse returns the first result.

Returns: `Settlement` with final amount and timestamp.

Raises:
- `InvoiceNotFound`: no open invoice with this id.
- `SettlementConflict`: a different settlement exists.

Side effects: charges the provider; appends an audit event.
```

Do not list parameters without their constraints. A type without units is ambiguous for anything numeric.

## HTTP and RPC endpoints

Extract from the route definition and handlers:

- Method and path, including path parameters and version prefix.
- Authentication and authorization requirements.
- Request schema: body, query, headers, constraints, defaults.
- Response schema per status code.
- Error responses: code, body shape, conditions, retryability.
- Idempotency, pagination, rate limits, and timeout behavior.
- Side effects and event emission.

Generate the reference from the IDL or annotations when available. Hand-written endpoint tables drift within one release.

## CLI commands

Extract from the parser and command tree:

- Command path and aliases.
- Positional arguments and flags: type, default, required, repeatable.
- Environment variables and config precedence.
- Exit codes and their meaning.
- Output formats and their stability.
- Destructive commands and required confirmations.

Capture `--help` output as a generated artifact and link it. Do not paraphrase flag behavior if the parser can state it.

## Configuration

Configuration is the most common source of support incidents. Document all of it.

| Field | Example | Why it matters |
|---|---|---|
| Key | `SETTLE_TIMEOUT` | Exact spelling and case |
| Type | duration | Parsing rules and invalid values |
| Default | `30s` | Behavior without configuration |
| Required | no | Startup failure mode |
| Precedence | flag > env > file | Conflict resolution |
| Constraints | `1s..5m` | What is rejected |
| Effect | retry budget | What changes for the user |

Read the loader, not the example config. Example configs are partial and often stale.

## Errors

Build an error catalog from error types and status mapping:

- Code or identifier, stable across versions.
- Human message, whether it is safe to show.
- Condition that produces it.
- Retryability and suggested action.
- Owner or subsystem.

Error messages are part of the contract when users see them. If a message is generated dynamically, document the pattern and the stable code, not the sentence.

## Data and schema

From migrations and models:

- Entity and purpose.
- Fields: name, type, nullability, default, constraints.
- Relationships and cardinality.
- Lifecycle: creation, update, deletion, retention.
- Indexes and uniqueness that affect behavior.
- Migration path and backward compatibility.

Do not publish internal schemas that are not a user-facing contract. If the API exposes a shape, document the shape at L3; keep the storage schema internal.

## Examples from tests

Use tests as the source of runnable examples.

- Find the test that exercises the documented behavior on the happy path.
- Extract the minimal setup, the call, and the asserted output.
- Reduce it to the smallest example that still passes.
- Run it if possible; otherwise mark it `[VERIFY]`.

Avoid examples that depend on hidden fixtures or global state. An example a reader cannot run is a liability.

## Versioning and deprecation

Every reference entry states applicability:

- Since version.
- Deprecated since version, replacement, removal date.
- Experimental stability marker.

Deprecation entry:

```markdown
> **Deprecated since 4.2.** Use `settle(invoice_id, idempotency_key=...)`.
> Removed in 5.0.
```

Deprecation is not deletion. Keep the entry until the behavior is removed, and link the migration guide.

## Generation policy

Generate when the source of truth can state the fact exactly:

- OpenAPI from annotations or IDL.
- CLI reference from the parser.
- Schema reference from migrations or models.
- Error catalog from error definitions.
- Changelog from merged PRs and labels.

Hand-write only what requires judgment: task framing, explanation, examples chosen for a reader, warnings, and migration guidance. Put generated content behind a marker and fail CI on regeneration diff.

## Extraction checklist

- Contract boundary classified for every documented name.
- Signatures include types, defaults, units, and constraints.
- Every error has a code, condition, and action.
- Configuration has defaults and precedence.
- Examples come from tests or runs.
- Version applicability and deprecation are stated.
- Internal details are excluded unless observable.
- Generated artifacts are marked and reproducible.
