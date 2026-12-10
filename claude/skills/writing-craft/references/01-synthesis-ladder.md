# The Synthesis Ladder

Compression is a design decision, not a lazy one. This reference defines how to answer at the right depth, how to explain something simply without falsifying it, and how to expand without padding when the reader asks for more.

## Why synthesis fails

Most bloated writing is not caused by too many ideas. It is caused by four habits:

1. **Warm-up prose** - sentences that announce the topic before saying anything about it.
2. **Restatement** - the same claim in two registers, usually once abstractly and once again in a summary.
3. **Defensive hedging** - qualifications stacked to avoid being wrong rather than to be precise.
4. **Coverage anxiety** - every adjacent fact included because leaving it out feels risky.

Each habit feels responsible. Each one pushes the real answer further from the reader.

## The ladder in practice

### Rung 1: one line

Use it when the reader asked a closed question or needs a decision.

- Answer first: "Yes, but only if the input is normalized."
- Do not add context the reader did not ask for.
- If the one line needs a caveat to be true, use a second clause rather than a second paragraph.

Avoid: "That's a great question. There are several factors to consider." This is a social move, not an answer.

### Rung 2: brief

Use it for summaries, chat answers, status updates, and abstracts.

Shape:

1. The claim or outcome.
2. The reason or mechanism.
3. The consequence, limit, or next action.

Three to six sentences. One concrete example at most. No heading required. If the reader needs a list to follow it, the material is already at the standard rung.

### Rung 3: standard

Use it for an explanation, a docs page, a review finding, or a section of a larger document.

Shape:

- One paragraph that states the problem and the answer.
- Two to four paragraphs that develop the mechanism, evidence, or procedure.
- A closing paragraph with the limit, trade-off, or next step.

Headings are optional. If used, they name content, not questions.

### Rung 4: deep

Use it when the user asks for a full treatment or the genre requires it: a paper, an audit, a specification, a grant, a manuscript review.

Shape:

- Summary for the reader who stops early.
- Context and definitions.
- Method or architecture.
- Evidence, examples, or results.
- Counterarguments, limitations, or failure modes.
- Implications and next actions.
- References or a verification list.

Deep does not mean long-winded. It means complete against a stated standard. If a section can be removed without weakening the argument, remove it.

## Choosing the rung

| Signal | Rung |
|---|---|
| "Quick question", "just tell me", "yes or no" | One line or brief |
| "Explain", "summarize", "what happened" | Brief, then offer more |
| "Write a page", "document this", "review this" | Standard |
| "Full paper", "exhaustive", "all cases", "audit" | Deep |
| Unspecified, explanatory | Brief, with a one-line expansion offer |
| Unspecified, document request | The genre's natural length |

When two signals conflict, honor the more specific one. A request for "a quick summary of this 40-page report" is Brief even though the source is long. A request for "the full review" is Deep even if the author is in a hurry.

## Simple without distortion

Simplification removes the reader's unnecessary work, not the claim's necessary conditions. Four tests:

1. **Does it survive a hostile paraphrase?** If a specialist would call the simplified claim false, it is too simple. Add the condition instead of dropping the claim.
2. **Is the causal chain intact?** "X causes Y" is simpler than a mechanism, but only use it when the evidence supports causation. Otherwise say "X is associated with Y".
3. **Is the uncertainty preserved?** "The treatment reduced symptoms in the trial" is simple and honest. "The treatment works" is simple and false if the trial was small.
4. **Is the example representative?** A vivid example can carry a concept, but it must not become the evidence for a general claim.

Plain language is not a lower register. It is the same argument with less friction.

## Expansion without padding

When the reader asks for more depth:

- Add the mechanism, not synonyms.
- Add the evidence, not adjectives.
- Add the exception or counterexample that changes the decision.
- Add the procedural step that the summary compressed.
- Add the source or verification path.

Do not:

- Restate the summary in a longer form.
- Add background the reader already has.
- Add a second example that proves the same point as the first.
- Add a "conclusion" that repeats the introduction.

A useful test: after expanding, the original brief should still be derivable from the deep version. If it is not, the two versions disagree.

## Compression recipes

| Source | Target | Operation |
|---|---|---|
| Meeting transcript | Decision memo | Keep decisions, owners, dates, and open questions; cut discussion |
| 20-page report | Executive summary | Keep claim, method, headline number, limit, recommendation |
| Long explanation | Chat answer | Keep claim, mechanism, consequence; move the rest to a follow-up offer |
| Paper | Abstract | Context, gap, approach, result, conclusion; no citations |
| Docs page | Quickstart | Prerequisites, shortest path, verification, link to depth |

Compression is lossy by design. The skill is knowing which loss the reader can afford.

## Anti-patterns

- **The runway**: two paragraphs before the answer. Cut to the answer, then add context.
- **The mirror**: repeating the question as a statement. The reader knows what they asked.
- **The hedge tower**: "It might possibly be argued that in some cases..." Choose the claim and state the condition.
- **The tour guide**: "Let's dive in", "In this article, we'll explore". Delete unless the genre expects it.
- **The equal-weight list**: ten points with no ranking. Rank by consequence or group them.
- **The false balance**: treating a settled question as contested to appear neutral.
- **The summary sandwich**: introduction that previews, body that repeats, conclusion that restates. Keep the body.

## Checklist

- [ ] The chosen rung is explicit when the request is ambiguous.
- [ ] The first sentence contains the claim or the outcome.
- [ ] Simplification preserves conditions and uncertainty.
- [ ] Expansion adds mechanism or evidence, not restatement.
- [ ] No paragraph exists only to announce another paragraph.
- [ ] The ending makes the last real point.
- [ ] The version could be cut in half without losing the argument.
