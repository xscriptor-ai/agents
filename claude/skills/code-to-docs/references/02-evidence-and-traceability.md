# Evidence, Anchors, and Traceability

Every documented claim has a cost: if it is wrong, the reader acts on it. Evidence discipline is how code-derived documentation earns trust. This reference defines the evidence grades, the anchor formats, the fact sheet, and the review protocol.

## The four grades

### E1 — Executed

You ran the code, command, or test and observed the result. E1 is the only grade that can support user-facing statements about exact output, timing, or failure messages.

Requirements:

- State the command and the environment (version, platform) in the working notes.
- Capture the observed output, not a remembered one.
- Re-run when the environment changes.

### E2 — Read and cited

You read the implementation and can point to the line that produces the behavior. E2 supports behavior statements in internal docs and most reference entries.

Requirements:

- Anchor: `path:line` or `path:Symbol`.
- Quote the condition, not the whole function.
- If the behavior depends on another module, either follow it or downgrade to E3.

### E3 — Inferred

The behavior follows from the composition of code paths you read, but you did not trace every branch. E3 is acceptable in a draft if labeled.

Wording: "appears to", "the code suggests", "expected to" plus the check that would confirm it.

### E4 — Unknown

No evidence. Do not assert. Write "not documented; verify by ..." and name the test, command, or owner that would resolve it.

## The fact sheet

Build a fact sheet before drafting. One row per claim.

| Fact | Grade | Anchor | Verified by | Notes |
|---|---|---|---|---|
| `settle` rejects duplicate keys | E2 | `internal/orders/service.go:88` | — | Returns existing settlement |
| Default timeout is 30s | E2 | `internal/config/config.go:41` | — | Env override `SETTLE_TIMEOUT` |
| Error 409 on conflict | E1 | — | `go test ./orders -run TestConflict` | Body contains `code` |
| Retry backoff is capped | E3 | `internal/retry/policy.go:22` | trace `Run` caller | Cap value unclear |

Rules:

- A row without a grade is not ready to write.
- A grade above E2 requires recorded evidence, not recollection.
- The fact sheet is the only source for the draft. Sentences that need facts outside it are a signal to extract, not to improvise.

## Anchor formats

Choose one format per project and keep it.

| Format | Use | Example |
|---|---|---|
| `path:line` | Precise, fast to locate | `internal/orders/service.go:88` |
| `path:Symbol` | Refactor-tolerant | `internal/orders/service.go:Service.Settle` |
| `path#fragment` | Docs and code in the same tree | `docs/architecture.md#retry` |
| URL | External specification | Pinned version URL |

Operational rules:

- Anchors are for internal artifacts, review comments, and traceability appendices. Do not put `path:line` in a user-facing procedure; users cannot use it and it rots.
- For public docs, keep a traceability appendix or generate the reference so the source is implicit.
- When a file is renamed, regenerate anchors or update the appendix in the same PR.
- Never cite a whole repository or a search engine for a specific behavior.

## Traceability appendix

For internal documents and audits, add an appendix that maps each section to its evidence.

```markdown
## Traceability

| Section | Grade | Evidence |
|---|---|---|
| Configuration | E2 | `internal/config/config.go:Load` |
| Conflict behavior | E1 | `TestConflict`, output attached to PR |
| Retry policy | E3 | `internal/retry/policy.go`; pending trace |
```

This appendix is cheap and makes reviews fast: a reviewer can challenge an anchor without rereading the prose.

## Uncertainty language

Use calibrated language that matches the grade.

| Grade | Allowed | Forbidden |
|---|---|---|
| E1 | "returns", "writes", "fails with" | "usually", "probably" |
| E2 | "returns when", "rejects if", "defaults to" | "always" unless no other path exists |
| E3 | "appears to", "expected to", "suggests" | "returns", "is" |
| E4 | "not documented; verify by ..." | Any assertion |

Do not stack hedges ("may potentially possibly"). One calibrated term is enough.

## Separation of observation, interpretation, decision

Every formal or architectural statement has three parts. Keep them distinguishable.

- **Observation.** What the code or measurement shows. Grade and anchor it.
- **Interpretation.** What it means for the reader. Own it as interpretation.
- **Decision.** What the team chose or recommends. Date it and name the owner.

A document that blends the three gives the reader no way to audit the conclusion. Put observations in reference and appendices, interpretation in explanation, decisions in L4.

## Review protocol

1. **Author pass.** Every claim has a grade; every E3 is labeled; every E4 has a verification request.
2. **Code owner pass.** Challenge anchors and high-risk claims: security, money, data loss, compatibility.
3. **Reader pass.** Follow the page literally. The first place you cannot proceed is a defect.
4. **Freshness pass.** Re-run the E1 commands; regenerate generated content; check links.
5. **Reject rule.** A review rejects the page if any E3 is written as E1/E2, or if a public surface is documented without a source.

## Failure modes

- **Confident guessing.** The most damaging failure; readers cannot distinguish it from verified text.
- **Anchor theater.** Anchors point to files, not lines, and reviewers do not check them.
- **Test-proof examples.** Examples are copied from a test that no longer passes.
- **Stale traceability.** The appendix was generated once and never refreshed.
- **Grade inflation.** A single successful run is presented as a guarantee.
- **Invisible unknowns.** The page omits hard-to-document behavior instead of labeling it.

## Minimum evidence bar by document type

| Document | Minimum bar |
|---|---|
| L0 docstring | E2 for contract; E1 or test for examples |
| L1 package README | E2 for every key and default |
| L2 architecture note | E2 for components; E3 allowed for emerging behavior |
| L3 reference | E1 or E2 for every entry; generated where possible |
| L3 tutorial | E1 for the full path |
| L4 specification or paper | E1 for measurements; E2+ citations for external claims |
