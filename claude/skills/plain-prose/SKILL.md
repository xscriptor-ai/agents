---
name: plain-prose
description: 'Plain technical prose reference: prosaic register for scientific and
  technical documents, sentence and paragraph discipline, anti-poetic rules, anti-normalized
  patterns that remove generic model prose, precision and rhythm, and a rewriting
  protocol. Use when writing or revising documentation, papers, reports, or explanations
  that must read plain and exact, or when prose drifts into poetry, marketing, or
  template boilerplate.'
---

# Plain Prose

Prosaic is a register, not a quality ceiling. It means the sentence does work: states a fact, draws a consequence, gives an instruction. It excludes two opposite failures. Poetic prose substitutes image and rhythm for evidence. Normalized prose substitutes template and symmetry for thought. Both feel finished and say less.

This pack defines the prosaic register for scientific and technical writing and gives the rewrite moves that recover it.

## When to use

- Writing docs, reports, papers, proposals, release notes, or explanations that must be plain and exact.
- Rewriting text that sounds like a poem, a pitch, or a model.
- Editing a draft that is technically correct but inflated, vague, or rhythmically flat.
- Setting a style for a documentation set, paper, or team.
- Translating prose while keeping its register.

## The register

| Failure | Sound | Example | Repair |
|---|---|---|---|
| Poetic | Image carries the claim | "The service breathes through a lattice of retries." | State the mechanism: "The service retries failed calls up to three times." |
| Normalized | Template carries the claim | "In today's fast-paced landscape, robust retries are not just a feature; they are a necessity." | Delete the frame; state the fact: "Retries cost latency but recover transient failures." |
| Prosaic | The claim carries itself | "Retry transient failures up to three times, then dead-letter the request." | — |

Prosaic prose is allowed to be interesting. It is not allowed to be ornamental at the expense of meaning.

## Core rules

1. **Every sentence states, argues, or instructs.** If it does none of the three, cut it.
2. **Concrete beats abstract.** Name the object, the number, the command, the condition. "The request fails after 30 seconds" beats "performance may degrade".
3. **One idea per paragraph.** First sentence states it; the rest develops it.
4. **No imagery as evidence.** A metaphor may name a concept once; it may not prove anything.
5. **No template cadence.** Avoid triads, "not only X but also Y", "from X to Y", rhetorical questions as openers, and "it is not just A; it is B".
6. **Verbs over nominalizations.** "Decide" not "make a decision"; "measure" not "perform a measurement".
7. **Vary length for clarity.** Short sentences for constraints and steps; longer only for causal chains that must stay together.
8. **Calibrated hedging.** Match certainty to evidence: "returns", "usually returns", "appears to return". No hedge stacks.
9. **Keep terms stable.** One name per concept for the whole document; define once.
10. **Write in the request language.** Keep identifiers, code, citations, and quoted text in their original form.
11. **No emojis, no exclamation marks in procedures, no motivational framing, no meta-commentary.**
12. **End when the point is made.** No summary paragraph that repeats the body.

## The prosaic test

Run these five questions on a paragraph:

1. What claim does it make? If you cannot state it in one sentence, it is not ready.
2. Which words would survive a hostile edit? Keep those; cut the rest.
3. Is there an image, a template phrase, or an abstract noun doing the work of a fact? Replace it.
4. Does the rhythm come from the argument or from symmetry? Keep the argument's rhythm.
5. Could a reader with the target knowledge act on it? If not, add the missing fact or link.

## Workflow

1. **Identify the job.** State the one thing the reader must know, decide, or do after reading.
2. **Diagnose the draft.** Label each paragraph: prosaic, poetic, normalized, flabby, clipped.
3. **Keep the load-bearing claims.** Extract them before rewriting; they are what must survive.
4. **Rewrite by sentence.** Put the actor and verb first; replace abstraction with fact; delete frames and ornaments.
5. **Fix rhythm last.** Vary length only where the argument changes pace; do not add cadence for its own sake.
6. **Re-check evidence.** Every number, name, version, and claim must still be supported.
7. **Read aloud.** Fix what trips, not what sounds pretty.

## Reference index

| File | Scope | Load when |
|---|---|---|
| `references/01-prosaic-register.md` | Definition, register dial, scientific-technical baseline, sentence and paragraph rules | Setting the baseline for a document or team |
| `references/02-anti-poetic.md` | Poetic tells in technical prose, why they fail, rewrite patterns, the narrow role of metaphor | A draft sounds literary or dramatic |
| `references/03-anti-normalized.md` | Generic model prose catalog: openings, triads, binary constructions, abstractions, hedges, auto-conclusions | A draft sounds like boilerplate or a model |
| `references/04-rhythm-and-precision.md` | Sentence variety for clarity, paragraph shapes, numbers, units, versions, hedging, terminology | Prose is flat, vague, or inconsistent |
| `references/05-rewriting-protocol.md` | Diagnosis, passes by severity, preserving meaning, before/after examples, checklists | Editing a draft without flattening it |

## Quality gates

- Every paragraph has one stateable claim.
- No sentence depends on imagery, symmetry, or template for its meaning.
- Numbers carry units; claims carry conditions; terms are stable.
- Hedging matches evidence; no stacked qualifiers.
- No template openings, triads, reveals, or auto-conclusions.
- No emojis, exclamation marks, motivational framing, or meta-commentary.
- The prose reads in the request language and keeps code and citations intact.
- Cutting the first and last sentences loses no information.

## Consumers

Use with `plain-prose-writer` for drafting and rewriting, and with `writing-craft`, `technical-writing`, or `scientific-writing` when the genre needs their structure. This pack is optional: agents must degrade gracefully and state the degraded mode if it is not installed.
