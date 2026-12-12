---
name: code-to-docs
description: 'Code-to-documentation extraction reference: reading strategy for unfamiliar
  codebases, symbol and flow mapping, evidence grades and traceability anchors, contract
  and API extraction, architecture and rationale recovery, and docs-as-code drift
  control. Use when turning source, tests, configuration, schemas, or diffs into documentation
  that must stay true to the code.'
---

# Code to Docs

Documentation derived from code is only as good as its evidence. This pack defines how to read a codebase, extract facts without inventing them, grade each claim, anchor it to a source location, and keep the result from drifting. It complements `documentation-levels`, which decides where the extracted fact belongs, and `technical-writing`, which shapes it for a reader.

## When to use

- Documenting an unfamiliar codebase, module, service, CLI, or library.
- Writing or regenerating an API reference from source.
- Recovering architecture, invariants, and failure modes before writing a design or onboarding doc.
- Updating docs after a diff, refactor, or dependency upgrade.
- Verifying that existing docs match the current code.
- Building a docs-as-code pipeline that fails when docs drift.

## Evidence ladder

Rank every statement before writing it. The rank decides the wording and the review path.

| Grade | Meaning | Allowed wording | Action |
|---|---|---|---|
| E1 Executed | You ran the code, test, or command and observed the result | "returns", "fails with", "writes" | Cite the command and version |
| E2 Read and cited | You read the code and can name `path:line` | "checks", "returns when", "rejects if" | Cite the anchor in the internal artifact |
| E3 Inferred | The behavior follows from code paths but was not traced end to end | "appears to", "is expected to" | Name the missing check |
| E4 Unknown | No evidence | "Not documented; verify by ..." | Do not assert |

Never upgrade a grade by rewriting it more confidently. A review that finds an E4 stated as fact must reject the page.

## Read order

1. **Boundary.** Read the package manifest, entry points, exports, routes, and CLI parser. Write down the public surface before reading implementations.
2. **Types and data.** Read the type definitions, schemas, migrations, and invariants. Types state more contract than prose does.
3. **Happy path.** Trace one real flow from entry point to effect. Note every branch that can change the outcome.
4. **Failure paths.** Read error types, validation, retries, timeouts, and fallbacks. Failures are the least documented and most needed.
5. **Configuration.** Read every environment variable, flag, default, and precedence rule.
6. **Tests.** Read tests as executable contracts: setup, inputs, expected output, and error cases.
7. **History.** Use `git log`, blame, and linked pull requests only for rationale, never for behavior.
8. **Operations.** Read deployment files, jobs, health checks, and dashboards for runtime assumptions.

Timebox each step. Stop reading when the next file cannot change the document you are writing.

## Core rules

1. **Code is the source of truth for behavior.** Tests describe intent; history describes reasons; neither overrides what the code does now.
2. **Separate what, why, and how.** What comes from code, why from tests and decisions, how from the reader's task.
3. **Document the public contract, not the implementation.** Callers depend on signatures, defaults, errors, and side effects, not private helpers.
4. **One fact, one anchor.** Keep `path:line` or `path:Symbol` for every extracted fact in the working notes or traceability appendix.
5. **Never invent an example.** Take examples from tests or run them. An invented example is an unverified claim.
6. **Label unknowns.** An explicit "verify by" is trustworthy; a confident guess is not.
7. **Generated beats hand-copied.** If a tool can state the signature, flag, or schema, generate it from source.
8. **Docs live in the repository.** Extract, write, review, and test them there, in the same PR as the change when possible.
9. **No secrets or internal data in examples.** Replace tokens, hostnames, account ids, and personal data with obvious placeholders.
10. **Write plainly.** No poetic framing, no marketing, no template cadence. See `plain-prose`.

## Extraction targets

| Target | Where to read | Capture |
|---|---|---|
| Public API | Exports, route tables, IDL, CLI parser | Names, signatures, defaults, errors, stability |
| Behavior | Entry-point handlers and core services | Inputs, outputs, side effects, ordering |
| Invariants | Types, assertions, validation, comments | Preconditions, postconditions, limits |
| Configuration | Config loader, env reads, schema | Key, type, default, required, precedence |
| Errors | Error types, status mapping, messages | Code, condition, retryability, user action |
| Data | Migrations, models, constraints | Entities, fields, relationships, lifecycle |
| Lifecycle | Startup, shutdown, schedulers, queues | Order, ownership, cleanup, retries |
| Concurrency | Locks, channels, transactions, workers | Shared state, ordering, idempotency |
| Rationale | Commits, PRs, ADRs, issue links | Decision, alternatives, constraints |
| Operations | Compose files, manifests, CI, dashboards | Runtime deps, health, limits, failure modes |

## Workflow

1. Define the surface and the target level before reading. Do not read the whole repository to write one page.
2. Build the symbol and entry-point map. Record public names and their anchors.
3. Trace the happy path and the failure paths; write the fact sheet with evidence grades.
4. Allocate facts to levels: L0 contract notes, L1 boundary, L2 architecture, L3 reference and tasks, L4 rationale.
5. Draft only from the fact sheet. If a sentence needs a fact that is not on the sheet, stop and extract it.
6. Verify what you can by running it; mark the rest explicitly.
7. Add anchors and a traceability appendix for internal documents; keep them out of reader-facing prose.
8. Run the drift checks: links, snippets, generation diff, coverage of public surfaces.
9. Ask the code owner to review the claims that carry the highest risk.

## Reference index

| File | Scope | Load when |
|---|---|---|
| `references/01-code-reading-strategy.md` | Boundary-first reading, symbol maps, flow tracing, timeboxing, when to stop | Opening an unfamiliar codebase |
| `references/02-evidence-and-traceability.md` | Evidence grades, anchors, fact sheets, provenance appendices, review protocol | Extracting or reviewing claims |
| `references/03-contracts-and-reference.md` | Signatures, routes, CLI, config, errors, examples from tests, deprecation | Writing reference from source |
| `references/04-architecture-and-rationale.md` | Boundaries, data flow, failure modes, concurrency, rationale from history | Writing architecture or design docs |
| `references/05-docs-as-code-and-drift.md` | Generation, snippet tests, coverage checks, CI, maintenance | Keeping docs true over time |

## Quality gates

- Every contract statement has an evidence grade and an anchor or a verification command.
- No example is invented; each comes from a test or a run.
- Public surfaces are complete: symbols, routes, commands, config, errors.
- Side effects, limits, and failure modes are stated where the reader will look.
- The document does not restate private internals as if they were contracts.
- Unknowns are labeled with the check that would resolve them.
- No secrets, internal hostnames, or personal data in examples.
- The prose is plain and the structure matches the target level.

## Consumers

Use with `code-docs-extractor` for extraction, `documentation-architect` for level and coverage decisions, and `technical-writer` or `plain-prose-writer` for shaping. This pack is optional: agents must degrade gracefully and state the degraded mode if it is not installed.
