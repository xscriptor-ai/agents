# Anti-Poetic Technical Prose

Poetic technical prose is not a style choice; it is an evidence defect. When an image or a cadence carries the claim, the reader receives emotion instead of information and cannot check the statement. This reference lists the tells, explains why they fail, and gives rewrite patterns.

## Why poetry fails in technical writing

- **Images are ambiguous.** "The system breathes" can mean any of six things. "The system polls every 10 s" means one.
- **Rhythm implies certainty.** A balanced sentence sounds true regardless of evidence. The cadence does the persuading.
- **Compression hides conditions.** Poetry removes qualifiers to stay musical; engineering claims need those qualifiers.
- **It ages badly.** An image tied to current context becomes noise in the next release.
- **It resists translation.** The image rarely survives another language; the fact would.

Poetry is legitimate in literary writing. In technical writing, its place is narrow: a single term chosen for memorability, clearly defined, never load-bearing.

## The tells

### Ornamental imagery

"The queue is a river that occasionally floods the workers."
"The API is the beating heart of the platform."

Repair: name the object and the behavior. "The queue can grow faster than the workers drain it, which delays settlement."

### Dramatic verbs

"crushes", "soars", "breathes", "whispers", "dances", "unleashes", "wakes up".

Repair: use the verb the mechanism uses: "increases", "retries", "fails", "starts", "writes".

### Anthropomorphism

"The database decides to reject the row."
"The service wants a restart."

Repair: name the rule. "The database rejects the row because the foreign key is missing."

### Aphorism and slogan

"Reliability is a habit, not a feature."
"Latency is the tax on ambition."

Repair: state the operational rule or delete. An aphorism in a runbook is a liability.

### Cinematic transitions

"Imagine a world where every deploy is safe."
"We have all been there: the pager goes off at 3 a.m."

Repair: state the scenario without the scene-setting. "A failed deploy at 3 a.m. requires a rollback path that one on-call engineer can run."

### False lyricism of lists

"Fast. Reliable. Secure."
"Build. Ship. Learn."

Repair: one factual sentence with specific claims. Three one-word sentences are rhythm without content.

### Metaphor as argument

"Caching is the immune system of the service."
"Therefore we should add a cache."

Repair: separate the metaphor from the argument. State the mechanism: cache hit rate, staleness bound, invalidation trigger. Then argue.

## The narrow role of metaphor

A metaphor can name a concept once when the concept has no short technical name and the image maps cleanly:

- "hot path" for the most frequently executed code inside a time-sensitive loop;
- "backpressure" for a signal that slows producers when consumers lag;
- "dead letter" for a queue of messages that exhausted retries;
- "blast radius" for the set of systems affected by a failure.

Rules:

- Define the term at first use.
- Never extend the metaphor. If the "heart" needs an "artery" in the next paragraph, the metaphor is doing too much.
- Never let the metaphor carry a claim or a number.
- Prefer the technical term when one exists.

## Rewrite patterns

| Poetic | Prosaic |
|---|---|
| "The cache breathes with traffic." | "Cache hit rate rises with repeated reads of the same keys." |
| "Retries bleed latency into the system." | "Each retry adds up to 2 s of latency." |
| "The worker drowns in the queue." | "The queue depth exceeds the worker's drain rate, so jobs wait." |
| "The API is the beating heart of the product." | "The API is the only public entry point; a failure stops all clients." |
| "We must harden the fortress." | "We must add authentication to the admin endpoint." |
| "The migration is a bridge to the future." | "The migration moves billing data to the new table with no downtime." |

## Keep the useful verb

Anti-poetic does not mean dead verbs. A precise, vivid verb is often the shortest correct word:

- "drops" a packet, "evicts" a cache entry, "seals" a message, "drains" a queue, "sheds" load.

The test: does the verb describe the mechanism? If yes, keep it. If it only adds feeling, replace it.

## When a draft feels poetic

1. Underline every image, dramatic verb, and slogan.
2. For each, ask: what fact is this standing in for?
3. Write the fact in plain syntax.
4. If the fact is not available, mark it unknown; do not let the image fill the gap.
5. Rebuild rhythm around the facts.

## Sentence-level repairs

- Split the balanced sentence into claim + condition.
- Move the condition next to the verb it constrains.
- Replace the abstract subject ("this reality", "the landscape") with the concrete actor.
- Remove intensifiers ("deeply", "profoundly", "utterly") that add intensity, not information.
- Replace "we" when it hides an owner: say "the payments team" or "the on-call engineer".

## Checklist

- No sentence depends on an image for its meaning.
- No slogan, aphorism, or cinematic opener.
- No anthropomorphic subject doing the work of a rule.
- Metaphors are defined once and never extended.
- Dramatic verbs describe the mechanism or are gone.
- Rhythm does not imply more certainty than the evidence.
- The prose would survive literal translation.
