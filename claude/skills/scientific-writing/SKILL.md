---
name: scientific-writing
description: 'Scientific paper and peer-review reference: IMRaD and variants, abstracts,
  evidence and statistics reporting, citations and venue fit, reporting guidelines,
  peer review, and response to reviewers. Use when drafting, revising, or reviewing
  a research manuscript, preprint, protocol, or grant.'
---

# Scientific Writing

Research prose has one job: let a qualified reader evaluate a claim and, if the claim holds, build on it. Everything else, including elegance, serves that job. This pack covers structure, evidence, venue conventions, review, and revision. It complements `writing-craft`, which handles voice, synthesis, and anti-generic prose.

## When to use

- Drafting or revising an abstract, section, manuscript, preprint, protocol, or grant.
- Choosing a structure for a study type or venue.
- Checking claim-evidence alignment, statistics reporting, or reproducibility.
- Reviewing a manuscript or responding to reviewers.
- Explaining a study to a non-specialist without distorting it.

## Core rules

1. **Contribution before prose.** State what is new, for whom, and why it matters in one sentence. If the sentence is vague, the paper is not ready.
2. **Claim-evidence map.** Every claim has data, a citation, or an explicit placeholder. No exceptions.
3. **Structure follows the study and the venue.** IMRaD is the default, not a law. Theory papers, case studies, systematic reviews, and methods papers have their own logic.
4. **Reproducibility is part of the result.** Report materials, versions, parameters, sample sizes, inclusion criteria, and analysis decisions.
5. **Uncertainty is data.** Report intervals, effect sizes, and limitations. Do not turn a non-significant result into a null claim without the right design.
6. **Never fabricate.** No invented citations, DOIs, statistics, sample sizes, or quotations. Mark unknowns for the author.
7. **Respect the genre's tense and voice conventions.** Past tense for what you did and observed; present tense for established knowledge and what figures show.
8. **Write for the reviewer who will reject you.** Make the contribution, the method, and the limits easy to find.
9. **No emojis, no marketing language, no generic AI phrasing.** The tone is precise, not enthusiastic.
10. **Disclose what must be disclosed.** Funding, conflicts, ethics approvals, data availability, and AI assistance.

## Depth control

| Mode | Trigger | Deliverable |
|---|---|---|
| Brief | abstract, summary, "explain this study" | Structured abstract or 3-6 sentences: context, gap, approach, result, limit. |
| Standard | section, draft, revision | Complete section or short manuscript with conventional structure. |
| Deep | full paper, grant, "exhaustive" | Full manuscript with subsections, limitations, reporting checklist, and verification list. |

For an explanatory request with no length specified, default to 3-5 paragraphs and offer the full treatment in one line. For a manuscript, the venue sets the length.

## Workflow

1. Identify the study type, venue, audience, and word limit.
2. Write the contribution sentence and the claim-evidence map.
3. Choose the section structure. Outline headings before prose.
4. Draft results and methods first. They constrain what the introduction and discussion may claim.
5. Draft the introduction as a funnel: problem, prior work, gap, approach, contribution.
6. Draft the discussion as interpretation, comparison, limitation, implication.
7. Write the abstract last. It must match the paper, not the hope.
8. Run the claim audit: title, abstract, results, discussion, conclusion.
9. Run the prose pass and the reference check.
10. Prepare the submission package: cover letter, reporting checklist, data and code statements.

## Reference index

| File | Scope | Load when |
|---|---|---|
| `references/01-paper-architecture.md` | IMRaD and variants, title, abstract, section moves, figures and tables | Structuring or restructuring a manuscript |
| `references/02-evidence-and-statistics.md` | Claim-evidence alignment, effect sizes, uncertainty, p-values, reproducibility | Checking results or writing methods and discussion |
| `references/03-citations-venues-and-reporting.md` | Citation practice, venue fit, reporting guidelines, submission package | Preparing a submission or choosing a journal |
| `references/04-peer-review-and-revision.md` | Review reports, decision categories, response letters, revision plans | Reviewing a paper or answering reviewers |

## Quality gates

- The contribution is visible in the title, abstract, and introduction.
- Every claim has evidence or a labeled placeholder.
- The abstract matches the paper and contains the headline number.
- Methods are reproducible by a competent reader.
- Results report uncertainty and match figures and tables.
- The discussion separates interpretation from speculation.
- Limitations are specific, not decorative.
- References are real, accurate, and complete.
- Reporting guidelines and ethics statements are present.
- No emojis and no generic AI phrasing.

## Consumers

Use with `scientific-writer` for drafting and `scientific-reviewer` for evaluation. The `scientific-researcher` agent may load it for literature work. This pack is optional: agents must degrade gracefully and state the degraded mode if it is not installed.
