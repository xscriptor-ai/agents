# Architecture and Rationale from Code

Architecture documentation describes components, boundaries, data flow, and failure modes. Code gives the structure; history and decisions give the reasons. This reference explains how to recover both without overreaching.

## Recover the structure

Start from directories only as a hint. Verify boundaries from imports and calls.

| Structure | What to extract | Source |
|---|---|---|
| Components | Responsibility, public interface, owner | Package roots, service entry points |
| Boundaries | What may depend on what | Import graph, module visibility |
| Data flow | Inputs, transforms, stores, outputs | Handlers, services, repositories |
| Contracts | Synchronous calls, events, schemas | IDL, message definitions, route table |
| State | Databases, caches, queues, files | Compose files, manifests, config |
| Lifecycle | Startup order, shutdown, jobs | `main`, supervisors, schedulers |
| Failure modes | Timeouts, retries, fallbacks, circuit breakers | Error paths, middleware, policy code |

Prefer a single diagram with five to nine boxes over an exhaustive map. A diagram nobody can update is worse than a list of components with links.

## Draw from observed structure

Rules for diagrams derived from code:

- Label edges with the mechanism: HTTP, gRPC, queue, shared database.
- Mark direction of dependency, not direction of data only.
- Distinguish synchronous from asynchronous edges.
- Note external systems and trust boundaries.
- Keep the diagram versioned with the code and regenerate it from source when a tool supports it.

Mermaid example:

```mermaid
flowchart LR
  Client -->|HTTPS| API[API service]
  API -->|SQL| DB[(Postgres)]
  API -->|publish| Q[[settlement queue]]
  Q -->|consume| Worker[Settlement worker]
  Worker -->|HTTPS| Provider[Payment provider]
```

## Trace data flow

For each primary operation, record:

1. Origin and authentication.
2. Validation and normalization.
3. Transformation and business rules.
4. Persistence and consistency boundaries.
5. Side effects: events, emails, provider calls.
6. Response and error mapping.

The data flow section of an architecture note is usually the one readers need most; it explains why a change in one component breaks another.

## Document failure modes as architecture

Failures reveal the real boundaries.

- **Timeouts and retries:** where they exist, their budget, and what happens when exhausted.
- **Fallbacks:** what degrades, what is hidden, and what the user sees.
- **Circuit breakers and bulkheads:** what is isolated from what.
- **Idempotency:** which operations can be retried safely and how keys work.
- **Backpressure:** queues, limits, and shedding behavior.
- **Consistency:** which reads can be stale and for how long.

Write failure modes as contracts: condition, observable effect, recovery. Link the runbook for operational steps.

## Recover concurrency and ordering

From locks, transactions, channels, and workers:

- Shared state and who owns it.
- Ordering guarantees between events or requests.
- Atomicity boundaries and isolation level.
- Worker count, partitioning, and duplicate delivery.
- Shutdown behavior and in-flight work.

Document only guarantees a caller can rely on. "Usually processed in order" is not a guarantee; say it is best-effort if it is.

## Recover rationale from history

Code shows what; decisions show why. Use:

```bash
git log --oneline --follow -- path/to/component
git log --merges --oneline
git log -S "retry_budget" --oneline
```

Look for:

- The commit that introduced the constraint, with its message.
- The pull request that rejected an alternative.
- The ADR or issue linked from a comment.
- The incident that triggered a fallback or a limit.

Rules:

- Quote the decision, not the diff.
- If the rationale is not written down, say so. "No recorded rationale" is a valid and useful statement.
- Distinguish the original reason from the current reason; both can be true.

## Write the architecture note

Structure:

1. **Purpose and scope.** What the note covers; what it does not.
2. **Context.** Users, external systems, constraints.
3. **Components.** Responsibility and interface, one paragraph each.
4. **Data flow.** The primary operation, step by step with anchors.
5. **Contracts.** Sync and async edges, schemas, ownership.
6. **Failure modes.** Timeouts, retries, degradation, consistency.
7. **Operational model.** Deployment, scaling, health, observability.
8. **Decisions.** Links to ADRs; open questions with owners.

Length follows the system, not a template. A one-service note can be one page; a platform needs a map plus per-component pages. Never inflate to look complete.

## Extract decisions into ADRs

When history reveals a decision with real alternatives, write or refresh an ADR:

- Context and constraints at the time.
- Decision and date.
- Alternatives and why they lost.
- Consequences, including the ones that are now painful.
- Conditions that would reopen the decision.

An ADR is not a design tutorial. Keep steps out; link the operational docs.

## Quality checks

- Every component has one responsibility and one owner.
- Every edge has a mechanism label and a direction.
- The primary data flow is traceable from entry point to effect.
- Failure modes state the observable effect and the recovery.
- Concurrency claims are stated as guarantees or explicitly best-effort.
- Rationale is attributed or marked unknown.
- The note links the reference and runbooks instead of duplicating them.
- The diagram and prose agree on names.

## Anti-patterns

- **Boxes without contracts.** A diagram where nobody knows what crosses the arrows.
- **Copied directory tree.** Structure without responsibilities or dependency rules.
- **Happy-path architecture.** No timeouts, retries, or degradation.
- **Invented rationale.** A plausible story with no commit, ADR, or owner behind it.
- **Stale diagram.** A picture that survived three refactors because nobody owns it.
- **Everything diagram.** One page with forty nodes that answers no question.
