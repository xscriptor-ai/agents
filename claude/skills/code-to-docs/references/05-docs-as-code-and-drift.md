# Docs as Code and Drift Control

Documentation extracted from code stays true only if it is tested like code. This reference covers generation, snippet testing, coverage checks, review workflow, and the maintenance loop.

## Put docs in the repository

- Store docs next to the code they describe or in one docs tree with explicit ownership.
- Review docs in the same pull request as the behavior change.
- Version docs with the product; release branches carry the docs for that release.
- Keep reader-facing docs free of internal anchors; keep traceability in internal appendices.

A docs site built from the repository is a deployment detail, not a source of truth.

## Generate what the source can state

| Artifact | Generator | Failure signal |
|---|---|---|
| API reference | OpenAPI, IDL, annotations | Generated diff on CI |
| CLI reference | Parser help output | Help text changed without docs |
| Schema reference | Migrations, models | Schema changed without regen |
| Error catalog | Error definitions | New code without a row |
| Config reference | Config schema | New key without a row |
| Changelog | Merged PR labels | Release without notes |

Rules:

- Generated files carry a header with source and command.
- CI regenerates and fails on diff.
- Authors never edit generated files by hand.
- Authored guidance links to generated reference; it does not restate it.

## Test code snippets

Snippets are claims. Test them.

1. Mark runnable snippets in fences with a language and, when needed, a metadata flag.
2. Extract snippets in CI with a small script.
3. Execute them in a clean environment with the documented versions.
4. Compare output when the example shows it.
5. Fail the build on error; do not auto-fix.

For examples that cannot run (hardware, paid API, destructive), mark them explicitly and add a reviewer checklist item.

```bash
# Example extraction sketch
python3 scripts/extract_snippets.py docs/ --lang bash --out /tmp/snippets
for f in /tmp/snippets/*.sh; do bash -n "$f" || exit 1; done
```

## Coverage checks

Coverage is measured against surfaces, not pages.

- Public symbols without a reference entry.
- Routes without method, auth, request, response, and errors.
- Commands without flags and exit codes.
- Config keys without defaults and precedence.
- Error codes without a catalog row.
- Public procedures without a verification step and a verified date.

Implement the check as a script that reads the surface inventory and the docs tree. Run it in CI and print the missing list with owners.

## Link and anchor checks

- Check internal links and fragments on every build.
- Cache external link checks; do not fail the build on a transient network error.
- Prefer stable anchors: heading slugs are more stable than line numbers.
- When a heading changes, update inbound links in the same PR.

## Review workflow

1. **Author.** Fact sheet with evidence grades; docs updated in the same PR as the code.
2. **Code owner.** Verify high-risk claims and anchors; reject grade inflation.
3. **Docs reviewer.** Check structure, level, plain prose, and task success.
4. **CI.** Links, snippets, generation diff, coverage.
5. **Release.** Regenerate, bump verified dates, publish.

Keep the review short. A docs review that requires reading the whole codebase again is a process defect; fix the fact sheet or the anchors instead.

## Drift signals to watch

| Signal | Meaning | Action |
|---|---|---|
| Generated diff in CI | Source changed, docs stale | Regenerate in the PR |
| Snippet failure | API or output changed | Fix snippet or docs |
| Support question about undocumented behavior | Coverage gap | Add the missing reference or task |
| Repeated reviewer correction | Contract not documented at L0 | Add docstring or comment |
| Broken link report | Structure changed | Update links or redirect |
| Old verified date on a critical page | Freshness breach | Re-run and update |

Treat drift signals as defects with owners, not as background noise.

## Maintenance by release

Add a docs step to the release checklist:

- [ ] Regenerate reference and schemas.
- [ ] Run snippets and quickstart smoke test.
- [ ] Update deprecations and migration notes.
- [ ] Refresh verified dates on changed pages.
- [ ] Check owners and review dates on L4 documents.
- [ ] Publish and verify the deployed site.

If the release process cannot run these steps, automate the ones that are mechanical and drop the ones nobody will do.

## Documentation debt

Track debt explicitly:

| Debt | Example | Repayment |
|---|---|---|
| Missing surface | New route without reference | Generate entry; add coverage check |
| Stale procedure | Quickstart uses removed flag | Re-run and fix; add snippet test |
| Mixed level | Tutorial contains reference table | Split; link |
| Orphan page | No owner, no audience | Delete or redirect |
| Inferred claim | "Appears to retry" left for a year | Trace and grade, or remove |
| Duplicated fact | Same default in three pages | Keep at owner level; link |

Review debt quarterly. A short, current doc set beats an exhaustive stale one.

## Tooling sketch

A minimal docs-as-code pipeline needs four parts:

1. A generator for each machine-statable surface.
2. A snippet extractor and runner.
3. A link and coverage checker.
4. A CI job that runs all three on pull requests and releases.

Keep the pipeline in the repository, versioned with the code. A pipeline that lives only in a CI vendor configuration is not reproducible.
