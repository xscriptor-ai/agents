# The Prosaic Register

Register is the distance, formality, and texture a text uses to relate to its reader. Scientific and technical writing needs one narrow range: close enough to be direct, formal enough to be precise, flat enough to let the claim carry the interest.

## What prosaic means

Prosaic prose:

- states facts and consequences in ordinary syntax;
- prefers concrete nouns and active verbs;
- keeps the claim in the main clause;
- uses rhythm to clarify structure, not to decorate;
- varies sentence length because thought varies, not because a template demands it;
- stops when the point is made.

Prosaic does not mean:

- colorless, clipped, or depersonalized;
- simple to the point of being vague;
- unable to use a vivid verb or a precise image-noun;
- without voice. Voice in technical prose is judgment: what you choose to foreground, what you refuse to smooth over, how you order the argument.

## The register dial

Choose the register from the genre and reader, then keep it steady.

| Genre | Distance | Formality | Rhythm | Typical failure |
|---|---|---|---|---|
| API reference | Close, neutral | High precision | Short, parallel | Fragmented entries with no context |
| How-to | Close, direct | Medium | Step-sized | Chatty narration between steps |
| Tutorial | Close, encouraging but plain | Medium | Steady | Hype and exclamation |
| Explanation | Medium | Medium-high | Varied by idea | Abstract nouns and metaphor |
| Paper | Medium-far | High | Deliberate | Passive stacks and nominalizations |
| Incident report | Close, factual | Medium | Short | Drama and blame |
| Release note | Close, neutral | Medium | Enumerative | Marketing framing |

Do not slide between registers inside one artifact. A reference that becomes motivational in the middle loses the reader's trust in the rest.

## Scientific-technical baseline

Use this as the default voice:

- **Actor first when the actor matters.** "The worker retries the call" not "the call is retried by the worker".
- **Present tense for current behavior.** "The parser rejects empty keys."
- **Past tense for what happened.** "The 4.2 release removed the flag."
- **Second person for instructions.** "Run the migration" not "the migration should be run".
- **Exact numbers and units.** "30 s", "2.4 MB", "p99 latency".
- **Define terms once, then use them unchanged.** Record choices in a style sheet.
- **State uncertainty at the claim, not around the paragraph.**
- **Prefer periods to semicolons and dashes.** A semicolon often hides a decision to keep two ideas together.

## Sentences

A prosaic sentence has:

1. One main claim.
2. A finite verb close to the subject.
3. Qualifiers next to what they qualify.
4. No more subordinate clauses than the claim needs.

Rules:

- Put the new information at the end. "The service dead-letters the request after three failed attempts" ends on the consequence.
- Keep subject and verb together. "The migration, which ran in staging for a week before production, removed the legacy table" delays the verb; split it.
- Cut sentence-opening frames: "It is important to note that", "In order to", "As a matter of fact".
- Convert nominalizations: "perform an analysis of" → "analyze"; "the implementation of" → "implementing" or "the code that implements".
- Use lists only for parallel items. A list cannot carry an argument; paragraphs do.

## Paragraphs

- First sentence states the claim.
- Middle sentences provide the reason, evidence, or mechanism.
- Last sentence draws the consequence or transitions by content, not by announcement.
- One topic per paragraph. If a sentence serves a different topic, move it.
- Length follows the claim. A one-sentence paragraph is a tool for emphasis or transition; use it deliberately.
- No paragraph should be removable without loss. If it is, remove it.

## Voice without performance

Personality in technical prose comes from:

- precise judgments: naming the trade-off instead of calling it "robust";
- refusal to hedge what is known;
- willingness to say what is missing;
- concrete examples chosen for the reader;
- a point of view about what matters.

It does not come from:

- first-person anecdotes in reference material;
- rhetorical questions;
- dramatic verbs;
- slogans;
- decorative metaphors.

## Common register breaks

| Break | Example | Repair |
|---|---|---|
| Marketing | "A seamless, powerful solution" | "A service that retries failed calls" |
| Poetry | "The queue sighs under load" | "The queue backs up under load" |
| Bureaucracy | "In the event that a failure occurs" | "If a call fails" |
| Academia | "It can be argued that performance may be adversely affected" | "Latency increases under load" |
| Chat | "So basically it just retries" | "It retries up to three times" |
| Template | "In today's evolving landscape" | Delete the frame |

## Calibration

| Evidence | Phrase | Avoid |
|---|---|---|
| Observed in a run | "returns", "fails with", "takes 30 s" | "usually" |
| Read in code | "returns when", "rejects if" | "always" without a total-path proof |
| Inferred | "appears to", "is expected to" | Any bare assertion |
| Unknown | "Not documented; verify by ..." | Guessing |

One qualifier per claim. "May potentially possibly" is noise, not care.

## Code and identifiers in prose

- Keep identifiers, commands, paths, and error codes in code spans and original spelling.
- Do not translate names; translate the explanation around them.
- Do not inflect a code span grammatically inside the span.
- When a term has both a product name and a generic name, choose one and define the mapping.

## The prosaic checklist

- The first sentence makes the claim.
- Every paragraph has one topic.
- No sentence exists only to announce another.
- Abstractions are backed by a fact, number, or example.
- Verbs are doing the work.
- Rhythm varies with the argument.
- Terms are stable.
- The ending stops.
- Removing the first and last sentences loses nothing.
