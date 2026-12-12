# Anti-Normalized Prose

Normalized prose is the opposite failure from poetry: it is prose produced by pattern rather than thought. It sounds professional, symmetric, and empty. Reviewers often call it "generic" or "AI-sounding". This reference catalogs the patterns and gives rewrite moves.

## What normalized prose is

Normalized prose:

- opens with a frame that could precede any topic;
- arranges claims in balanced triads and binary constructions;
- uses abstract nouns where a fact belongs;
- hedges uniformly, regardless of evidence;
- closes by restating the body;
- keeps every sentence at the same medium length;
- prefers the process ("performing an analysis of") to the act ("analyzing").

It is a compression artifact of style, not a mark of a particular model. Humans write it too under deadline. The fix is the same: replace the pattern with the claim.

## The catalog

### 1. The universal opening

- "In today's fast-paced digital landscape, ..."
- "In an era of evolving technology, ..."
- "As organizations continue to ..."
- "When it comes to X, ..."
- "It is important to note that ..."

Repair: delete the frame and start with the claim. If the first sentence still works, the frame was never needed.

### 2. The balanced triad

- "fast, reliable, and secure"
- "design, build, and ship"
- "people, process, and technology"

Repair: state which property matters and why, with a number if possible. "Deploys take under 10 minutes and roll back in one command."

### 3. The binary reveal

- "It is not just a tool; it is a platform."
- "This is not about speed; it is about trust."
- "Not only X but also Y."

Repair: make the single claim. If there are genuinely two claims, write two sentences with their own evidence.

### 4. The range construction

- "from small startups to large enterprises"
- "from onboarding to production"

Repair: name the actual endpoints and why they matter. "The configuration has two profiles: single-node for development and replicated for production."

### 5. The abstraction stack

- "leverage robust solutions to drive impactful outcomes"
- "a seamless, scalable, end-to-end experience"
- "best-in-class practices"

Repair: replace each abstraction with the mechanism, number, or artifact. "The service retries three times and dead-letters after 30 s."

### 6. The uniform hedge

- "may potentially", "could possibly", "it might be argued"
- "generally tends to often"

Repair: choose the grade of certainty and state it once. "In staging, the call usually completes in 200 ms." One qualifier.

### 7. The process noun

- "perform an analysis of" → "analyze"
- "make a decision" → "decide"
- "the implementation of the plan" → "implementing the plan"
- "provide a description of" → "describe"

Repair: restore the verb and the actor.

### 8. The announce-then-deliver

- "In this section, we will explore..."
- "Let's dive into..."
- "The following paragraphs describe..."

Repair: delete the announcement. Use a heading or start with the content.

### 9. The auto-conclusion

- "In conclusion, X is important."
- "Ultimately, the key takeaway is..."
- "By following these steps, you can achieve success."

Repair: end on the last fact or next action. If a summary is required by genre, make it a decision list, not a restatement.

### 10. The fake specificity

- "numerous", "various", "several", "many" without a number.
- "significantly improves performance" without a metric.

Repair: give the count, the range, or the benchmark. If unknown, mark it.

### 11. The symmetrical list

Every bullet has the same shape, length, and grammatical form, even when the content is asymmetric.

Repair: let items differ in length. Group by meaning. Do not pad short items to match long ones.

### 12. The meta-commentary

- "This is a great question."
- "As we discussed earlier..."
- "It goes without saying..."

Repair: delete. The reader does not need the transcript.

## Why these patterns survive

- They are safe: they cannot be wrong because they say nothing checkable.
- They are fast: no extraction required.
- They pattern-match the genre: they look like documentation, papers, and marketing.
- They flatter: "robust", "seamless", "powerful" imply quality without evidence.

The cure is evidence discipline. A sentence that cannot be checked because it makes no claim is not precise, it is empty.

## Rewrite procedure

1. **Extract the claim.** Underline the sentence that would survive a hostile edit.
2. **Name the actor.** Who does what, under which condition.
3. **Add the number or artifact.** Replace qualitative praise with a measurable or concrete object.
4. **Pick one certainty level.** Match it to E1-E4 evidence from `code-to-docs`.
5. **Cut the frame.** Delete openers, announcements, and conclusions that restate.
6. **Check the rhythm.** If every sentence is 18 to 24 words, vary deliberately by splitting long causal chains and merging short enumerations.
7. **Read for personality.** If the text could be pasted into any other document, it is still normalized.

## Before and after

| Normalized | Prosaic |
|---|---|
| "In today's fast-paced environment, robust observability is essential." | "Without request traces, the 5-minute incident diagnosis becomes a 40-minute search." |
| "The platform provides a seamless, scalable experience." | "The platform handles 2,000 requests per second per node and fails over in under 30 seconds." |
| "It is not just documentation; it is a culture." | "Docs are reviewed in the same pull request as code and tested in CI." |
| "We leverage best practices to drive outcomes." | "We run migrations with expand-contract and roll back by reverting the deploy." |
| "Various improvements were made." | "Retries are capped at three; the default timeout dropped from 60 s to 30 s." |
| "In conclusion, security matters." | "Rotate the signing key every 90 days; the runbook is linked below." |

## Personality without gimmicks

A human voice in technical prose comes from choices, not decorations:

- choosing the decisive fact and putting it first;
- naming uncertainty instead of hiding it;
- refusing a tidy triad when the reality has two or four parts;
- admitting what the evidence does not cover;
- using a precise verb instead of a generic one;
- letting one sentence be short and another long because the content differs.

These choices are invisible to a style checker and obvious to a reader.

## Checklist

- No opening frame that could precede any topic.
- No triad, binary reveal, range construction, or auto-conclusion used as structure.
- Every abstraction resolves to a mechanism, number, or artifact.
- One certainty level per claim, matched to evidence.
- Verbs, not process nouns.
- No announcement of what the text will do.
- Lists shaped by content, not symmetry.
- The ending stops on a fact or an action.
