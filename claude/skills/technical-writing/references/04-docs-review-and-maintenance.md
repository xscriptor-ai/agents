# Docs Review and Maintenance

Documentation decays quietly. This reference covers how to review docs for task success, how to test them, and how to keep them true after the product changes. It also covers runbooks, release notes, and the operational documents that fail hardest when stale.

## Review levels

| Level | Question | Reviewer |
|---|---|---|
| Accuracy | Is every statement true for the current version? | Subject-matter expert |
| Task | Can the reader finish the job? | Reader from the target audience |
| Structure | Is the page the right type and in the right place? | Docs owner or information architect |
| Style | Does it follow the project's style and terminology? | Editor or style checker |
| Accessibility | Can it be navigated and understood by everyone? | Accessibility reviewer or automated checks |
| Maintenance | Will it stay true, and who owns it? | Docs owner |

Do not ask one reviewer to do all six levels. Accuracy and task success are different tests.

## Accuracy review

- Walk the procedure against the current build, not the version in the screenshot.
- Check every command, flag, path, environment variable, default, limit, and error message.
- Check version applicability and deprecation notices.
- Check that generated reference matches the schema.
- Check links, anchors, and cross-references.
- Flag unverifiable claims as `[VERIFY]` with the source that would settle them.
- Never mark a page verified if you only read it. Verification means execution or a primary source.

## Task review

The task test is simple: give the page to someone from the target audience and watch them use it.

1. Define the task and the starting state.
2. Ask the reader to complete the task without help.
3. Record the first point where they stop, guess, or backtrack.
4. Ask what they expected at that point.
5. Fix the page, not the reader.

A five-person test finds most blockers. You do not need statistical significance; you need the first failure.

Check:

- Is the goal obvious from the title and first screen?
- Are the prerequisites actually sufficient?
- Does the reader know where they are in the procedure?
- Is the expected result visible after each step?
- Does the reader know what to do when a step fails?
- Is there a clear end state and next step?

## Structure review

- Is the page one Diataxis type? If it mixes types, split it.
- Is there a canonical page for this topic, or does it duplicate another?
- Is the page reachable from navigation, not only from search?
- Are the headings descriptive and in order?
- Is the depth appropriate for the page type?
- Are related pages linked in the right direction?

## Style review

- Does the page follow the project voice and terminology?
- Are UI labels and identifiers exact?
- Are numbers, dates, and units consistent?
- Are warnings placed before the action?
- Is link text descriptive?
- Is the text free of the generic AI lexicon and cadence?
- No emojis, no decorative icons, no false enthusiasm.

## Accessibility review

- Heading levels are sequential and descriptive.
- Images that carry meaning have alt text; decorative images have empty alt text.
- Link text makes sense out of context.
- Tables have header rows and do not rely on color.
- Instructions do not assume a mouse, vision, or a specific screen size.
- Color contrast meets the project's standard.
- Video and audio have captions or transcripts.
- The page works with keyboard navigation and a screen reader.

## Docs-as-code checks

Run these in CI:

| Check | Tool examples | Failure means |
|---|---|---|
| Links and anchors | lychee, markdown-link-check | Dead end for the reader |
| Snippets | mdbook test, Sphinx doctest, custom runner | Example does not work |
| Style | Vale, textlint | Inconsistent or unclear prose |
| Spelling | codespell, cspell | Typos and inconsistent names |
| Front matter | schema validation | Missing owner, version, or title |
| Generated reference | schema diff | Docs and API disagree |
| Build | site build | Page does not publish |

What CI cannot check: accuracy against the running product, task success, and whether the page belongs in the set. Those need humans.

## Findings

Use the same severity scale as code review:

- **Blocker** - the task cannot be completed, data can be lost, or the behavior is dangerous.
- **Major** - the reader must guess or leave the page; a parameter or step is missing.
- **Minor** - friction, inconsistency, or polish.

Every finding needs a location, evidence, reader impact, and a fix. "Could be clearer" is not a finding.

## Ownership and maintenance

- Every page has an owner, a version scope, and a last-verified date.
- Owners review pages on a schedule tied to release cadence, not to a yearly audit.
- Pages that cannot be owned should be archived or deleted.
- Deprecation is a documented event: banner, replacement link, removal date.
- Redirect removed URLs; do not return a 404 for a page that moved.
- Keep an archive with a clear banner rather than deleting history silently.

Maintenance triggers:

- A release changes behavior, defaults, limits, or errors.
- A dependency upgrade changes install steps.
- A support ticket reveals a missing prerequisite.
- A search query with no good result reveals a missing page.
- A screenshot no longer matches the UI.
- A generated schema changes.

## Runbooks

A runbook is documentation for a stressed reader. It must work at 3 a.m.

- Start with the symptom and the impact, in the reader's words.
- State the first diagnostic command and what its output means.
- Give the mitigation and the rollback, each with exact commands.
- State the escalation path and the conditions for using it.
- Include the blast radius and the safety checks before any destructive action.
- Link to dashboards, logs, and the service owner.
- Keep it short enough to scan and specific enough to execute.
- Test the runbook in a game day or a staging incident.

Do not write a runbook as an essay. Number the actions. Put the dangerous ones behind a warning and a confirmation step.

## Release notes and changelogs

- Write for the user, not for the commit log.
- Group by impact: breaking, added, changed, fixed, deprecated, security.
- State the affected versions and the migration step for breaking changes.
- Link to the full changelog and the upgrade guide.
- Use the product's terms, not internal ticket names.
- Do not market a bug fix as a feature.
- Keep an "Unreleased" section in the changelog.

## ADRs, RFCs, and design docs

- **ADR** - one decision, its context, alternatives, and consequences. Immutable once accepted; supersede rather than edit.
- **RFC** - a proposal for comment, with scope, design, alternatives, and open questions.
- **Design doc** - the full technical design for a significant change; link the ADRs it produces.
- **Postmortem** - timeline, impact, root cause, detection, response, and action items with owners. Blameless, specific, and tracked.

These documents are not tutorials. They record why, so future readers do not relitigate a decision without evidence.

## Checklist

- [ ] Accuracy was verified against the current build.
- [ ] At least one target reader completed the task.
- [ ] The page is one Diataxis type and has a canonical home.
- [ ] Style and terminology follow the project guide.
- [ ] Accessibility checks pass.
- [ ] Links, snippets, and generated reference are tested in CI.
- [ ] Every finding has location, evidence, impact, and fix.
- [ ] The page has an owner, version scope, and verification date.
- [ ] Runbooks are tested and scannable.
- [ ] Release notes state impact and migration.
- [ ] No emojis and no generic AI phrasing.
