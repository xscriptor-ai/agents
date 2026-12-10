---
name: technical-writing
description: 'Technical documentation reference: Diataxis doc types, READMEs, tutorials,
  how-to guides, API reference, runbooks, style and terminology, docs review, docs-as-code,
  and maintenance. Use when writing, restructuring, or reviewing product and developer
  documentation.'
---

# Technical Writing

Documentation is part of the product. A reader uses it to complete a task, recover from an error, or decide whether the product fits. This pack covers document types, procedures, reference, style, review, and the maintenance practices that keep docs true. It complements `writing-craft`, which handles synthesis, voice, and revision.

## When to use

- Writing or restructuring a README, quickstart, tutorial, how-to, reference, runbook, changelog, or release note.
- Turning an implementation or support thread into documentation.
- Defining a style guide or terminology for a doc set.
- Reviewing docs for accuracy, task success, or accessibility.
- Setting up docs-as-code checks and ownership.

## Core rules

1. **The reader has a job.** Identify the job before choosing the page type. A page that teaches, solves, states, and explains at once does none of them well.
2. **Docs follow Diataxis.** Tutorial, how-to, reference, and explanation are separate jobs. Mixing them is the most common structural failure.
3. **The product is the source of truth.** Read the code, schema, CLI, and tests. Never document behavior from memory.
4. **Every procedure is testable.** Prerequisites, steps, expected result, and a verification step. If you cannot run it, mark it `[VERIFY]`.
5. **Warnings precede danger.** A destructive command needs the warning, the backup step, and the rollback before the command.
6. **One term per concept.** Record the choice. Inconsistent names break search and trust.
7. **Accessibility is not optional.** Heading order, link text, alt text, table headers, and plain language.
8. **Docs are code.** They live in version control, are reviewed, and are tested for links, snippets, and style.
9. **No emojis, no marketing filler, no generic AI phrasing.** The tone is direct and useful.
10. **Maintain or delete.** A page without an owner or a verification date becomes a liability.

## Depth control

| Mode | Trigger | Deliverable |
|---|---|---|
| Brief | "quickstart", "summary", "how do I..." | Shortest correct path with prerequisites and verification. |
| Standard | "document this feature" | Complete page of the right type, with troubleshooting and links. |
| Deep | "reference", "full docs", "audit" | Doc set with information architecture, completeness checks, and maintenance plan. |

Match the artifact: a README is short; a reference is exhaustive; a runbook covers every known failure mode. Do not pad.

## Workflow

1. Define the reader, the job, the environment, and the product version.
2. Choose the doc type. If the page needs two types, split it.
3. Read the source of truth and collect the exact commands, flags, values, and errors.
4. Outline headings before prose. Each section serves the job.
5. Write the shortest correct procedure, then the reference details, then the explanation.
6. Add verification, troubleshooting, and next steps.
7. Run the checks: links, snippets, style, spelling, and a fresh-reader walkthrough.
8. Record the owner, the version, and the last-verified date.

## Reference index

| File | Scope | Load when |
|---|---|---|
| `references/01-doc-architecture.md` | Diataxis, doc sets, README, navigation, versioning, docs-as-code | Designing or restructuring a documentation set |
| `references/02-instructions-and-reference.md` | Procedures, prerequisites, verification, API reference, errors, examples | Writing steps or reference pages |
| `references/03-style-and-terminology.md` | Voice, tense, word choice, terminology, warnings, accessible language | Setting style or fixing inconsistent docs |
| `references/04-docs-review-and-maintenance.md` | Review checklist, usability tests, links and snippets, ownership, runbooks, release notes | Reviewing or maintaining docs |

## Quality gates

- The doc type matches the reader's job.
- The promise is visible in the first screen.
- Prerequisites and verification exist.
- Commands, paths, versions, and links are verified or labeled.
- Terminology is consistent across the set.
- Warnings precede the action they protect.
- Code examples are complete and consistent with the prose.
- Accessibility structure is sound.
- The page has an owner and a verification date.
- No emojis and no generic AI phrasing.

## Consumers

Use with `technical-writer` for drafting and `technical-docs-reviewer` for evaluation. The `docs-writer`, `markdown-architect`, and `content-editor` agents can load it for structural work. This pack is optional: agents must degrade gracefully and state the degraded mode if it is not installed.
