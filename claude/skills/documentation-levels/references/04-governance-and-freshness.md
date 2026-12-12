# Governance, Freshness, and Drift Control

A documentation set degrades through four mechanisms: the product changes, the readers change, the links rot, and the authors leave. Governance is the set of small mechanisms that keep the set true: ownership, freshness triggers, generation, checks, and retirement.

## Ownership

Every artifact needs one owner who can approve changes. Ownership is not authorship; it is the duty to keep the artifact true.

| Artifact | Owner | Escalation |
|---|---|---|
| L0 comments and docstrings | Code owner of the file | PR reviewer |
| L1 package docs | Package maintainer | Platform lead |
| L2 root README, CONTRIBUTING | Maintainer team | Project lead |
| L2 runbooks | On-call rotation | Incident commander |
| L3 tutorials, how-tos | Product or developer experience | Product lead |
| L3 reference | API or CLI owner | Platform lead |
| L4 decisions, specs, papers | Decision owner | Review board |

Record the owner in the artifact or in a `CODEOWNERS`-style map. An artifact with no owner is a candidate for deletion, not a candidate for adoption.

## Freshness triggers

A date is weak; an event is strong. Attach each artifact to the event that invalidates it.

| Level | Trigger | Required action |
|---|---|---|
| L0 | Any edit to the unit | Update the docstring or comment in the same commit |
| L1 | Public surface or config change | Update the package docs and changelog in the release PR |
| L2 | Build, test, deploy, or process change | Update the guide, diagram, or runbook in the same PR |
| L3 | Release or behavior change | Run the task, update the page, bump the verified date |
| L4 | New evidence, changed constraints, review date | Reopen, amend, or supersede the document |

Automate the trigger where possible: a config schema change should fail CI when the reference is not regenerated; a route addition should fail when the OpenAPI document is stale.

## Generated versus authored

Generate anything the source of truth can state exactly: signatures, flags, defaults, schemas, error codes, routes, permissions, changelogs from commits.

```bash
# Examples of generation commands worth wiring into CI
api-spec generate --from ./src --out docs/reference/openapi.yaml
cli --help > docs/reference/cli.txt
schema-doc --schema ./migrations --out docs/reference/schema.md
```

Rules:

- Mark generated files with a header naming the source and the command.
- Never hand-edit generated files; fix the source or the generator.
- Keep authored explanation next to generated reference by linkage, not by copying.
- Version the generator with the product so the output is reproducible.

## Drift detection in CI

Keep the checks cheap and deterministic. A failing check must tell the author what to change.

- **Links.** Check internal links and anchors. External link checks are best-effort with a cache.
- **Code snippets.** Extract fenced snippets and compile or execute them. Mark non-runnable snippets explicitly.
- **Coverage.** Fail when a public symbol, route, command, or config key has no reference entry.
- **Generation.** Regenerate artifacts and fail on diff.
- **Terminology.** Check a glossary or allowlist for banned synonyms.
- **Procedures.** Run the smoke procedure of the quickstart in a clean container.
- **Ownership.** Fail on docs without an owner field.
- **Dates.** Warn when a page passes its review date without a new verification.

Do not add checks you cannot maintain. A flaky docs check trains authors to ignore the pipeline.

## Deprecation and removal

Deprecation is a documented state, not a deletion.

1. Mark the behavior deprecated with the version, the replacement, and the removal date.
2. Keep the old reference entry until removal, with a visible warning.
3. Add a migration note at L3 and a changelog entry.
4. Remove the artifact after the product removes the behavior; archive it only if a reader still needs the history.

Dead pages are worse than missing pages because they produce confident wrong decisions. Delete or redirect pages with no owner, no audience, and no traffic.

## Audits

Run a lightweight audit each release or quarter.

- Rebuild the surface inventory and coverage matrix.
- List artifacts without owners or freshness triggers.
- Sample three procedures and follow them literally.
- Check generated artifacts against the current source.
- Review L4 documents whose review date has passed.
- Report the smallest set of fixes that removes the highest reader risk.

An audit produces a repair list with owners and dates, not a report that ends in a drawer.

## Metrics that matter

Avoid vanity metrics such as page count or word count. Track:

- Coverage of public surfaces by level.
- Percentage of pages with owner and verified date.
- Number of failing generation or snippet checks.
- Age of the oldest unverified procedure for a critical task.
- Support questions traceable to a missing or wrong page.

Use the metrics to choose the next repair, not to rank authors.

## Incident follow-through

When an incident reveals a documentation defect, record it in the postmortem and fix the artifact at the owning level. Common outcomes:

- A missing rollback step becomes an L2 runbook entry.
- An undocumented config default becomes an L1 table row.
- A misleading error message becomes an L0 fix plus an L3 error-catalog row.
- A wrong architectural assumption becomes an L4 ADR amendment.

The fix is complete when the artifact's freshness trigger has fired once without producing the same incident.
