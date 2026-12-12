# Rewriting Protocol

Rewriting is where plain prose is made. Drafting produces the claims; rewriting removes what hides them. This protocol is designed to preserve meaning, evidence, and voice while cutting poetry and template cadence.

## Pass 0 — Read for the claim

Read the draft once without editing. For each paragraph, write in the margin the one claim it makes. If you cannot state the claim in one sentence, the paragraph has no claim or several. Mark it for restructuring rather than line editing.

Keep:

- the load-bearing claims;
- numbers, names, versions, and conditions;
- decisions and their reasons;
- anything the reader must act on.

## Pass 1 — Structure

- Move the answer to the first sentence of the section.
- Order by consequence, not chronology, unless the genre requires a sequence.
- Split paragraphs with more than one claim.
- Merge paragraphs that are one claim split for length.
- Delete sections that restate another section.
- Check that headings state content, not "Introduction" or "Overview" where a factual heading would help.

## Pass 2 — Register diagnosis

Label each paragraph:

| Label | Symptom | First move |
|---|---|---|
| Poetic | Image, dramatic verb, slogan | Write the fact the image stands for |
| Normalized | Frame, triad, binary reveal, abstraction | Delete the frame; name the mechanism |
| Flabby | Qualifier stacks, process nouns, redundancy | Cut modifiers; restore the verb |
| Clipped | Fragments, telegraphic lists, missing conditions | Restore subject, verb, and condition |
| Prosaic | Claim in main clause, concrete, stable terms | Leave it alone |

Do not rewrite a prosaic paragraph just to mark it as edited. Unnecessary rewriting flattens voice.

## Pass 3 — Sentence surgery

Apply in this order:

1. **Actor and verb.** Find who does what. Put them at the front when the actor matters.
2. **Main clause.** Move the claim out of subordinate clauses.
3. **Concreteness.** Replace each abstraction with a number, object, command, or condition.
4. **Conditions.** Attach each condition to the claim it limits.
5. **Cuts.** Delete frames, announcements, hedges that add no information, and duplicate explanations.
6. **Length.** Split sentences with more than one claim; merge sentences that share a claim and subject.

## Pass 4 — Rhythm

Read aloud. Fix only:

- accidental meter from repeated clause shapes;
- runs of same-length sentences;
- endings that trail off instead of landing on the consequence;
- choppy sequences that a single causal sentence would carry better.

Do not add cadence, alliteration, or imagery. Rhythm serves the argument.

## Pass 5 — Evidence re-check

Rewriting can silently change a claim. Check every:

- number, unit, date, version;
- condition ("when", "unless", "if");
- modal verb (must, should, can, may);
- named owner or team;
- citation and quotation.

If a fact was lost in the rewrite, restore it even if the sentence gets longer. Precision outranks smoothness.

## Pass 6 — Terminology

- One term per concept.
- Define at first use; do not redefine later.
- Keep code spans and product names in original spelling.
- Check the style sheet for rejected synonyms.

## Severity for review comments

| Severity | Meaning | Examples |
|---|---|---|
| Major | Changes meaning, evidence, or safety | Dropped condition, wrong number, missing warning |
| Minor | Hurts clarity or register | Template opener, abstraction, triad, flat rhythm |
| Nit | Preference | Comma, capitalization, word choice within style |

Report major issues with the corrected sentence. Do not rewrite the whole document in a review; point to patterns.

## Before and after: poetry

Before:

> The cache is the beating heart of the platform. It breathes with every request, whispering answers before the database can stir.

After:

> The cache answers repeated reads before they reach the database. A miss costs one database round trip; the default TTL is 60 s.

What changed: image → mechanism; anthropomorphism → behavior; vague benefit → condition and number. The paragraph is longer because it now carries facts.

## Before and after: normalized

Before:

> In today's fast-paced landscape, observability is not just a nice-to-have; it is a critical enabler of reliability. Teams must leverage robust tooling to drive seamless outcomes.

After:

> Without request traces, diagnosing a failed settlement takes about 40 minutes. With traces, the failing dependency is visible in the first minute.

What changed: frame deleted; binary reveal removed; abstractions replaced by a before/after measurement. The claim now has a cost and a benefit.

## Before and after: flabby

Before:

> It is important to note that in the event that the retry limit is exceeded, the system will potentially possibly dead-letter the request.

After:

> When the retry limit is exceeded, the service dead-letters the request.

What changed: opener removed; hedge stack collapsed to a definite behavior supported by E2 evidence; condition kept.

## Preserving the author's voice

- Keep distinctive but precise word choices.
- Do not replace a specific verb with a generic one.
- Do not smooth a deliberate short sentence into a longer one.
- If a metaphor is doing legitimate naming work and is defined, keep it.
- If the author signals uncertainty, preserve it; do not harden the claim for style.

## Review checklist

- Every paragraph has one claim.
- No image, slogan, or template carries meaning.
- Conditions and numbers survived the rewrite.
- One certainty level per claim.
- Terms are stable and defined once.
- Rhythm varies with the argument.
- The ending stops.
- The rewrite is shorter or clearer, not merely different.
