# Authoring Rules by Level

Each level has its own template and its own failure modes. These rules assume the level has already been chosen with the coverage matrix; they cover how to write it once chosen.

## L0 — Comments, docstrings, and names

**Names.** A good name removes the need for a comment. State the unit, the constraint, or the side effect: `timeout_ms`, `normalize_unicode`, `open_exclusive`. Rename before documenting.

**Docstrings.** Cover the contract, not the implementation:

- One sentence of purpose.
- Parameters with type, unit, allowed range, and default.
- Return value including empty or null cases.
- Errors raised or returned, with conditions.
- Side effects: I/O, mutation, network, logging, locks.
- Invariants and preconditions the caller must maintain.

```python
def settle_invoice(invoice_id: str, *, idempotency_key: str) -> Settlement:
    """Settle an open invoice exactly once.

    Args:
        invoice_id: Open invoice identifier.
        idempotency_key: Caller-generated key; reuse returns the first result.

    Returns:
        Settlement with the final amount and timestamp.

    Raises:
        InvoiceNotFound: No open invoice with this id.
        SettlementConflict: A different settlement already exists.

    Side effects:
        Charges the payment provider and appends an audit event.
    """
```

Keep the docstring true when the signature changes. Treat a docstring as part of the public surface for any exported symbol.

**Comments.** Write a comment when the code cannot carry the reason: a constraint, a workaround, a subtle ordering, an unsafe assumption. Include a link when the reason lives elsewhere.

```rust
// SAFETY: caller guarantees `len <= capacity`; checked at the boundary above.
let tail = unsafe { slice::from_raw_parts(ptr.add(len), capacity - len) };
```

Do not comment what the next line says. Do not leave TODOs without an owner, a date, and a condition for closing them.

**Inline examples.** Prefer executable examples (doctests, compile-fail tests) over prose. An example that is not run is a claim, not a test.

## L1 — Package or module documentation

Use this skeleton for a package README:

1. One paragraph: what the package does and who it is for.
2. Install command with the supported versions.
3. Minimal working example, complete and runnable.
4. Configuration table: key, type, default, required, description.
5. Compatibility and stability statement.
6. Errors and limits, or a link to the reference.
7. Links: repository, changelog, license, issue tracker.

Keep these rules:

- State the public surface explicitly. Name what is internal and may change.
- Document every configuration key with its default and precedence. A key that fails silently is a support ticket.
- Keep integration steps here; link the repository setup guide instead of copying it.
- Version the compatibility promise. "Supports Python 3.12+" ages differently than "supports 3.12 and 3.13".

## L2 — Project documentation

**Root README.** Answer in this order: what this is, who it serves, the shortest path to see it work, where the detailed docs live. Put the five must-run commands near the top. Avoid feature inventories that are not matched by working code.

**Development guide.** Prerequisites with versions, install, build, test, lint, run, debug, and cleanup. Every command must be copy-pasteable from a clean checkout. State expected output when it prevents ambiguity.

**Architecture overview.** One diagram, one page. Components, responsibilities, boundaries, data flow, external dependencies, and where to change what. Link ADRs for the reasons. Do not duplicate the API reference.

**ADR template.**

```markdown
# ADR-0007: Retry settlement calls with capped backoff

- Status: accepted
- Date: 2026-12-12
- Owners: payments team

## Context
Provider failures spike during month end. Immediate retries worsen the spike.

## Decision
Retry idempotent settlement calls up to three times with jittered backoff,
then dead-letter the request.

## Alternatives
- No retries: loses transient successes.
- Unlimited retries: amplifies outages.

## Consequences
- Higher tail latency for transient failures.
- Dead-letter queue requires an operator runbook.
- Budget: at most 3 attempts per request.
```

**CONTRIBUTING.** Branch naming, commit format, review requirements, test expectations, release process. If CI enforces it, say so and link the workflow file.

**Runbook.** One page per failure mode: symptom, impact, diagnosis, mitigation, rollback, escalation. Every action is a copy-pasteable command with its expected result. Warnings precede destructive steps. Include how to verify recovery.

## L3 — Product and user documentation

L3 is four distinct artifacts. Do not merge them.

**Tutorial.** A single guaranteed path for a beginner. Prerequisites, numbered steps, expected output at each checkpoint, one working result at the end. No alternatives, no parameter tables, no theory. Test it from a clean environment.

**How-to guide.** A named problem and its solution. State the problem, the assumptions, the steps, and the verification. Link explanations and reference instead of inlining them. Offer one alternative only when readers commonly need it.

**Reference.** State facts in a predictable shape. For an API entry:

- Signature and version constraints.
- Parameters: type, required, default, constraints, units.
- Return value and shape.
- Errors with codes and conditions.
- One minimal example and its output.
- Related entries.

Reference is generated wherever possible. Hand-written reference must cite the source and be checked at release.

**Explanation.** Build a mental model: concepts, boundaries, trade-offs, and why the design is this way. No step sequences. Use diagrams when relationships matter. End with links to the tasks and reference that apply the concept.

**Error catalog.** One row per code: code, message, meaning, cause, user action, retryable, owner. Group by subsystem. This table saves more support time than any tutorial.

## L4 — Formal and durable documents

Use this structure for design docs, RFCs, specifications, and papers:

1. **Problem and scope.** What is decided or claimed, and what is out of scope.
2. **Context.** Prior art, constraints, requirements, and the evidence that exists.
3. **Options.** At least two real alternatives, with trade-offs and cost.
4. **Decision or claim.** Precise enough to be falsified or implemented.
5. **Evidence.** Measurements, references, reproduction steps, data provenance.
6. **Consequences.** Operational, security, privacy, cost, compatibility, migration.
7. **Open questions.** Named, owned, with a date to resolve.
8. **Review.** Reviewers, date, and conditions that reopen the decision.

Rules:

- Separate observation, interpretation, and decision. Label each.
- Cite sources precisely enough to be found and checked. Do not cite an entire website for a specific number.
- Report uncertainty with a range or a confidence statement, not with vague adjectives.
- State what would change the conclusion.
- Keep the abstract and conclusion free of claims not supported in the body.

## Cross-level checks

Before publishing an artifact at any level:

- Does every claim trace to code, test, measurement, or a cited source?
- Is the audience single and named?
- Does the artifact link to the levels it depends on instead of copying them?
- Are unverified statements labeled?
- Is there an owner and a freshness trigger?
- Would removing the first paragraph lose the answer? If not, cut it.
- Does the prose state facts in plain language without poetic framing or template cadence?
