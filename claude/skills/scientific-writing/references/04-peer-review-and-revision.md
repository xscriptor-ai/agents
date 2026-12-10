# Peer Review and Revision

Peer review is a structured argument about whether a claim is supported and whether the field should trust it. This reference covers writing a review, choosing a recommendation, and responding to reviewers without capitulating or fighting.

## What review is for

A review answers three questions for the editor:

1. Is the question important and the contribution real?
2. Is the evidence sufficient for the claims?
3. Can the manuscript be improved enough to publish?

It answers two questions for the authors:

1. What is the strongest version of this work?
2. What must change before it can be trusted?

It is not a place to display expertise, enforce taste, or demand the paper the reviewer would have written.

## Review formats

### Triage

Use for a quick assessment before a full read.

- The claim in one sentence.
- Whether the design can support it.
- The top three issues.
- A recommendation: send for review, reject, or transfer.

### Standard report

- Summary of the manuscript in the reviewer's words.
- Strengths, specific.
- Major findings, ordered by consequence.
- Minor findings, grouped by section.
- Reproducibility and reporting gaps.
- Recommendation with a short rationale.
- Optional comments to authors.

### Deep report

Use when the manuscript is close to a decision or the methods are complex.

- Standard report plus a claim-evidence map.
- A statistics and design audit.
- A reproducibility checklist.
- Line-level comments.
- An explicit statement of what would change the recommendation.

## Reading order

1. Abstract and conclusion: what is claimed?
2. Introduction: is the gap real and is the contribution positioned correctly?
3. Methods: can the design answer the question?
4. Results: do the data support the claims, with uncertainty?
5. Discussion: are the interpretations proportionate?
6. References and reporting: is the scholarship complete?
7. Figures and tables: are they accurate, legible, and self-contained?

Read methods before results. A result cannot be interpreted without knowing how it was produced.

## Writing findings

Every finding should be actionable and located.

```
[Major|Minor] [Section, page, line] Problem. Why it matters. What would resolve it.
```

Good findings:

- Name the specific analysis, claim, or figure.
- Explain the consequence for the reader or the validity of the result.
- Offer a resolution the authors can implement.
- Distinguish a flaw from a preference.

Weak findings:

- "The writing needs improvement." Which passages, and why?
- "More experiments are needed." Which question, and why can the current data not answer it?
- "The statistics are unclear." Which test, which assumption, which number?

## Major versus minor

**Major** findings affect the validity, interpretation, or trustworthiness of the central claim:

- The design cannot answer the question.
- The analysis is inappropriate or misreported.
- The claim outruns the evidence.
- A key confounder is unaddressed.
- The sample or measurement is inadequate for the inference.
- The contribution is not novel relative to uncited work.
- Ethics or reporting requirements are violated.

**Minor** findings affect clarity, completeness, or presentation:

- Missing definition, unit, or caption detail.
- Inconsistent terminology or numbers.
- A figure that is hard to read.
- A citation that is inaccurate but not load-bearing.
- A paragraph that could be tightened.

Do not inflate minor issues into major ones to justify a recommendation. Do not bury a fatal flaw among typos.

## Recommendation

| Category | Meaning |
|---|---|
| Accept | Publishable as is, or with editorial corrections only. Rare. |
| Minor revision | The core is sound; specific, bounded changes are needed. |
| Major revision | The core may be sound, but substantial rework and re-review are required. |
| Reject and resubmit | The work could succeed as a new submission after major changes. |
| Reject | The contribution or evidence is insufficient for this venue. |

State the rationale in two or three sentences tied to the major findings. If the venue uses scores, map your judgment to the scale and explain any mismatch.

## Tone

- Critique the work, not the authors.
- Be direct and specific; politeness without substance wastes the authors' time.
- No sarcasm, no rhetorical questions, no emojis, no exclamation marks.
- Do not say "obviously" or "clearly" about something the authors missed; it is condescending and often wrong.
- Acknowledge uncertainty in your own judgment. "I could not assess X" is a valid finding.
- Keep confidential material confidential.

## What not to do

- Do not demand citations to your own work.
- Do not require a different study you would have designed unless the central claim depends on it.
- Do not reject for style when the science is sound and the venue can copyedit.
- Do not accept because the topic is fashionable.
- Do not let a single flaw stand in for a full evaluation.
- Do not rewrite the manuscript in the review. Point to the fix and let the authors write it.

## Responding to reviewers

A response letter is a point-by-point argument, not a defense.

### Structure

For each comment:

1. Quote the comment in full or summarize it accurately.
2. State what you did, with the location of the change.
3. If you disagree, explain why with evidence, and offer an alternative change.
4. If the change requires new data or analysis, report it and state the result.

Example:

> **Reviewer 1, comment 3.** "The authors should control for baseline severity."
>
> We added baseline severity as a covariate in the primary model (Methods 2.4, Table 2). The treatment effect remains positive and its interval excludes zero (4.1 points, 95% CI 0.8-7.4). We also report the unadjusted estimate in Supplementary Table S3 for transparency.

### Principles

- Address every comment, even the ones you disagree with.
- Be concise. A long response does not make a weak argument stronger.
- Do not argue about tone. If a reviewer was harsh, answer the substance.
- Do not promise changes you cannot make.
- If a requested experiment is impossible, explain the constraint and offer the best available evidence.
- If the reviewer is wrong, say so once, with the evidence, and move on.
- Do not add a new claim that the paper cannot support just to satisfy a reviewer.

### Revision plan

Before writing the letter, build a table:

| Comment | Decision | Change | Location | Status |
|---|---|---|---|---|
| R1.1 baseline severity | Accept | Added covariate | Methods 2.4, Table 2 | Done |
| R1.2 new cohort | Decline | Out of scope; added limitation | Discussion 4.3 | Done |
| R2.1 figure caption | Accept | Defined error bars | Figure 4 caption | Done |

This table keeps the response complete and shows the editor that the revision is systematic.

### Disagreement

- Restate the reviewer's point fairly before disagreeing.
- Cite evidence or the paper's scope, not preference.
- Offer a compromise when the science allows: a sensitivity analysis, a limitation paragraph, a clearer claim.
- Accept that the editor decides. If the decision is unfair in a factual or procedural sense, appeal once, briefly, with evidence.

## Revision as a writer

- Treat a major revision as a rewrite of the argument, not a patch of the prose.
- Re-run the claim audit after adding analyses; new results may change the abstract and conclusion.
- Update the abstract, title, figures, and conclusion to match the revised paper.
- Check that the response letter and the manuscript agree.
- Re-read the whole paper after the revision. Reviewers can tell when only the highlighted sections were updated.

## Checklist

- [ ] The claim and design are stated correctly in the review.
- [ ] Methods were read before results.
- [ ] Findings are specific, located, and actionable.
- [ ] Severity reflects consequence.
- [ ] The recommendation follows from the major findings.
- [ ] No fabricated citations and no self-citation pressure.
- [ ] Tone is direct and respectful.
- [ ] Every reviewer comment has a response and a manuscript change.
- [ ] The response letter and manuscript agree.
- [ ] No emojis and no generic AI phrasing.
