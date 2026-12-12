# Coverage, Mapping, and Moving Content Between Levels

A documentation audit asks two questions: what surfaces exist, and which surfaces have an artifact at the level their audience needs. This reference provides the inventory method, the coverage matrix, the promotion and demotion rules, and a catalog of mixed-level defects.

## Inventory the surfaces

List every surface a reader can touch. Do not start from the existing docs directory; start from the product.

| Surface class | Where to find it | What to record |
|---|---|---|
| Exported symbols | Package entry points, public modules | Name, signature, stability, side effects |
| Commands | CLI parser, bin scripts, task runner | Subcommand, flags, defaults, exit codes |
| HTTP or RPC endpoints | Route table, service definitions, IDL | Method, path, auth, request, response, errors |
| Configuration | Env reads, config loader, schema | Key, type, default, required, precedence |
| Data model | Migrations, schema files, ORM models | Entity, fields, constraints, lifecycle |
| Errors | Error types, codes, messages | Code, meaning, retryability, user action |
| Jobs and events | Schedulers, queues, consumers | Trigger, payload, delivery guarantee, retries |
| Operational tasks | Deploy scripts, runbooks, dashboards | Task, access, risk, rollback |
| Decisions | ADR folder, PR labels, design docs | Decision, status, date, owner |

Mark duplicates. The same surface discovered in two places is a single surface with two entry points, not two facts.

## Build the coverage matrix

Use one row per surface and one column per level. A cell holds the artifact path, `generated`, `gap`, or `n/a`. `n/a` needs a reason.

| Surface | L0 | L1 | L2 | L3 | L4 |
|---|---|---|---|---|---|
| `parse_config` | docstring | config table | — | reference entry | — |
| `POST /orders` | handler docstring | — | — | API reference + how-to | order lifecycle ADR |
| `deploy` script | comments | — | runbook | — | security review |
| retry policy | comment | — | — | error catalog | design doc |

Rules for reading the matrix:

- An L3 reference row without an L0 docstring means the reference was invented, not extracted. Fix the source first.
- An L0 fact that no L1 or L3 surface references may be an internal detail. That is allowed; it does not need to be promoted.
- An L2 artifact that restates L3 content is duplication. Link instead.
- A row with L4 but no L2 or L3 is suspicious: the decision is documented but the behavior is not.

## Promotion and demotion

**Promote** when a fact is needed by a second audience, when a fact is repeatedly explained in review comments, or when a fact must survive a refactor.

| From | To | Trigger | Rule |
|---|---|---|---|
| L0 comment | L1 package doc | Integrators keep asking | Move the contract, leave the reason |
| L0 docstring | L3 generated reference | Users need the signature | Generate; never hand-copy |
| L1 package doc | L2 overview | Contributors cannot see the system | Summarize the boundary; link the package |
| L3 how-to | L2 runbook | Operators repeat the procedure | Rewrite for incident pressure with rollback |
| L2 discussion | L4 ADR | The decision has alternatives and consequences | Rewrite as context, decision, alternatives, consequences |

**Demote** when a higher-level artifact has become a copy of code or a stale summary.

- Replace restated signatures and defaults with a generated reference or a link.
- Replace narrated implementation detail with a comment at the decision point.
- Delete a summary that adds nothing to the thing it summarizes.

## Mixed-level defects

| Defect | Symptom | Repair |
|---|---|---|
| Tutorial with reference dumps | The reader is taught and referenced at once; steps are interrupted by parameter tables | Keep the smallest path in the tutorial; move the table to reference and link |
| Reference with teaching prose | Entries explain concepts instead of stating facts | Move explanation to a concept page; keep entries terse |
| Package README duplicates root README | Two setup sections diverge | Keep integration setup at L1; link the repository guide at L2 |
| Spec that is a feature pitch | No scope, alternatives, or evidence | Rewrite as L4 or downgrade to an L3 announcement |
| Code comment narrates the line | Comment matches the code token by token | Delete; keep only the why |
| ADR that is a tutorial | Steps instead of a decision | Move steps to L2/L3; record the decision at L4 |
| Changelog that is a blog post | Persuasion and narrative | Keep released changes, versions, and migration notes |
| Runbook with no rollback | Mitigation only | Add rollback, escalation, and verification |

## Mapping audiences to levels

| Audience | Primary levels | Secondary levels | Typical entry point |
|---|---|---|---|
| Maintainer | L0 | L1, L4 | The file |
| Integrator | L1 | L0, L3 | Package README |
| Contributor | L2 | L0, L4 | Root README, CONTRIBUTING |
| Operator | L2 | L3 | Runbook |
| End user | L3 | L2 | Quickstart |
| Reviewer or auditor | L4 | L2 | Design doc, spec, paper |

Map each artifact to one primary audience. An artifact with two primary audiences is two artifacts.

## Coverage checks worth automating

- Every exported public symbol has a docstring or is explicitly marked internal.
- Every route, command, and config key appears in generated reference.
- Every reference entry links back to a source anchor during review.
- Every L3 procedure has a verification step and a last-verified date.
- Every ADR has a status and a date.
- Every runbook has a rollback section.
- Every page has an owner.

## Example: a service with one endpoint

Inventory surfaces: one endpoint, two config keys, one error family, one deploy job, one retry decision.

Coverage decisions:

- L0: handler docstring states auth, idempotency, and side effects; config loader comments explain precedence.
- L1: not applicable; the service is not a distributed package.
- L2: root README with local run and test; runbook for deploy and rollback; ADR for the retry policy.
- L3: API reference generated from the route definition; one how-to for the primary task; error catalog row for each error code.
- L4: one design doc covering the retry policy and its failure budget.

The matrix shows six artifacts for five surfaces. Nothing is duplicated, every audience has an entry point, and every fact has a single home.
