# Documentation Architecture

A documentation set is an information system, not a pile of pages. This reference covers the Diataxis model, doc-set structure, READMEs, navigation, versioning, and the docs-as-code workflow that keeps the system honest.

## The Diataxis model

Four document types, two axes: practical versus theoretical, study versus work.

| Type | Reader mode | Promise | Example |
|---|---|---|---|
| Tutorial | Learning | "I can do it with guidance" | Build a first app |
| How-to guide | Working | "I can solve this task" | Configure SSO |
| Reference | Working | "I can look up the facts" | API parameters, CLI flags |
| Explanation | Learning | "I understand why" | Architecture, trade-offs |

Rules:

- A tutorial is a lesson: one safe path, no choices, no digressions. The author is responsible for success.
- A how-to is a recipe: assumes competence, addresses a real task, allows alternatives. The reader is responsible for adaptation.
- A reference is a mirror of the product: complete, consistent, neutral, structured for lookup, not for reading.
- An explanation is a discussion: context, design decisions, trade-offs, alternatives. It does not instruct.

Mixing types is often the root cause of a confusing page. A tutorial that stops to explain every option loses the learner; a reference that teaches loses the expert; a how-to that explains the theory buries the step.

## Mapping a doc set

Start with the reader's journeys, not with a folder tree.

1. List the audiences: evaluator, new user, operator, integrator, contributor.
2. List the jobs: install, configure, integrate, operate, troubleshoot, upgrade, extend.
3. Map each job to a doc type.
4. Identify the shortest path for the most common job.
5. Identify the pages that every journey needs: overview, quickstart, authentication, errors, limits, changelog.
6. Mark pages that do not belong to a journey. Delete, merge, or move them.

A useful default set:

```
README.md                 entry point and shortest path
docs/
  tutorials/              learning paths, one per audience
  how-to/                 task recipes
  reference/              API, CLI, config, errors, limits
  explanation/            architecture, concepts, trade-offs
  operations/             runbooks, monitoring, backups, upgrades
  releases/               changelog and migration notes
```

The names can vary. The separation should not.

## README

The README is the front door. It answers five questions in the first screen:

1. What is this?
2. Who is it for?
3. Why would I use it?
4. How do I try it in the shortest correct way?
5. Where do I go next?

A good README:

- States the product and its category without marketing language.
- Shows a minimal working example, tested.
- Lists prerequisites, including versions.
- Links to installation, configuration, and API reference.
- Shows where to get help and how to contribute.
- States the license.
- Fits on one or two screens for the essentials.

A README is not the full documentation. It is the map and the first step.

## Navigation and information architecture

- Order by the reader's journey, not by the internal module structure.
- Keep the most common task within two clicks of the landing page.
- Use descriptive labels. "Authentication" beats "Auth & security stuff".
- Keep one canonical page per topic. Duplicate pages diverge.
- Use cross-links for related tasks, but do not make the reader chase a chain.
- Put the version selector and the search where the reader expects them.
- Provide a "next step" at the end of tutorials and how-tos.

## Versioning

- State the product version a page applies to. "Applies to 3.x" is enough when behavior is stable.
- Keep docs for supported versions. Archive the rest with a banner.
- Document breaking changes in migration guides, not only in the changelog.
- Use conditional content only when the build system supports it reliably; otherwise split the page.
- Pin code examples to versions. An unpinned install command will break.
- Date the last verification when the product moves quickly.

## Docs-as-code

Documentation should be built, reviewed, and tested like code.

Practices:

- Docs live in the same repository as the product, or in a repository with a documented sync process.
- Changes to behavior and docs land in the same pull request when possible.
- Reviewers include a subject-matter expert and, for critical pages, a reader who is not the author.
- CI checks links, anchors, code fences, spelling, and style rules.
- Snippets are imported from tested source files when the toolchain supports it.
- Generated reference (from OpenAPI, protobuf, CLI help, or docstrings) is never hand-edited.
- Owners are recorded in `CODEOWNERS` or front matter.
- A page without an owner is a maintenance risk.

Tooling categories:

| Job | Typical tools |
|---|---|
| Static site | MkDocs, Docusaurus, Sphinx, Hugo, Starlight |
| Link checking | lychee, markdown-link-check |
| Style | Vale, textlint, custom rules |
| Spelling | codespell, cspell |
| Snippets | mdbook tests, Sphinx doctest, Docusaurus code imports |
| API reference | OpenAPI/Swagger, Redoc, Buf, TypeDoc, rustdoc |
| Search | built-in site search, Algolia, Pagefind |

Do not add a tool that the team will not maintain. A broken checker is worse than none.

## Content lifecycle

| Stage | Action |
|---|---|
| Draft | Outline, source of truth collected, type chosen |
| Review | Technical accuracy, task walkthrough, style |
| Publish | Versioned, linked, indexed, searchable |
| Monitor | Feedback, search queries, support tickets |
| Maintain | Re-verify on release; fix or archive |
| Retire | Redirect to the replacement, remove from navigation |

Feedback channels that work: a "Was this page helpful?" control, a docs issue template, support-ticket tagging, and search-query review. Feedback without an owner is noise.

## Anti-patterns

- **The everything page**: tutorial, reference, and marketing in one document.
- **The orphan**: a page reachable only by search, with no navigation path.
- **The duplicate**: two pages that both claim to be canonical.
- **The stale screenshot**: UI that no longer exists.
- **The untested snippet**: code that cannot run.
- **The mystery prerequisite**: a step that assumes an undocumented setup.
- **The versionless page**: behavior that changed two releases ago.
- **The dead-end**: a procedure with no verification or next step.
- **The wall of prose**: a reference that must be read to be used.

## Checklist

- [ ] Each page belongs to one Diataxis type.
- [ ] The doc set covers the main reader journeys.
- [ ] The README answers what, who, why, how, and where next.
- [ ] Navigation follows the reader's tasks.
- [ ] Version applicability is stated.
- [ ] Docs are reviewed and tested with the code.
- [ ] Every page has an owner and a verification date.
- [ ] Duplicates and orphans are removed or redirected.
- [ ] Tooling is maintained and enforced.
- [ ] No emojis and no generic AI phrasing.
