# Rhythm and Precision

Prosaic prose still needs rhythm. Without variation, even accurate text becomes unreadable. The difference from poetry is purpose: rhythm in technical writing encodes structure and emphasis, never atmosphere.

## Sentence rhythm for clarity

- **Short sentences carry constraints, steps, and conclusions.** "Run the migration. Verify the row count."
- **Longer sentences carry causal chains that must stay together.** "When the queue exceeds its limit, the producer blocks until a worker drains an entry, which slows ingestion instead of dropping writes."
- **Alternate by content, not by pattern.** If two neighboring sentences are both long, check whether one can split at its main clause.
- **Avoid accidental meter.** Three parallel clauses ending the same way sound like a slogan. Break the pattern or add specificity.
- **End paragraphs on the consequence.** The final stress position is the most memorable; use it for the point.

A useful diagnostic: read the paragraph aloud. If it sounds like a list of similar waves, vary the sentence boundaries. If it sounds choppy, merge the clauses that share a subject and a claim.

## Paragraph shapes

| Shape | Use for | Structure |
|---|---|---|
| Claim → reason → consequence | Most technical paragraphs | One sentence each |
| Condition → mechanism → effect | Failure and behavior descriptions | If/then/so |
| Contrast pair | Trade-off or decision | X does A; Y does B; choose by Z |
| Enumerative | Parallel options or requirements | Intro sentence + list + closing condition |
| Narrative | Incident recap or procedure | Time-ordered, short sentences |

Do not use a single shape for a whole document. A page of claim-reason-consequence paragraphs is as tiring as a page of triads.

## Precision: numbers and units

- Attach units to every number: `30 s`, `2.4 MB`, `p99`, `3 attempts`.
- State the basis: per request, per node, per tenant, under load.
- Use ranges when the measurement is a range; do not present a best case as typical.
- Distinguish decimal and binary units: MB vs MiB.
- Round deliberately. `0.1 s` and `100 ms` are the same number with different implications; choose one.
- Give the sample and environment for benchmarks: hardware, version, dataset, concurrency.
- Date measurements. A benchmark without a date is folklore.

## Precision: versions and compatibility

- Name the version floor and the tested ceiling: "Python 3.12-3.15".
- State deprecations with the version and the replacement.
- Avoid "latest"; it changes without a diff.
- When behavior differs across versions, document the difference rather than averaging it.

## Precision: conditions

Every behavioral claim has a condition. Make it visible.

- "Returns `409` when a settlement already exists."
- "Retries transient errors; does not retry `422`."
- "Caches for 60 s unless the `no-cache` header is present."

Unconditional wording is only for total paths. If you have not traced every path, state the condition or downgrade the claim.

## Hedging calibration

| Evidence | Verb | Qualifier |
|---|---|---|
| Executed, reproducible | "returns", "takes", "writes" | None or environment |
| Read, single path | "returns when" | Condition |
| Read, multiple paths | "usually returns", "returns if" | Named condition |
| Inferred | "appears to", "is expected to" | The check needed |
| Unknown | "Not documented" | The verification step |

Avoid: "might", "may", "could" used to avoid deciding; "clearly", "obviously", "of course" used to skip the reason; "very", "highly", "extremely" used to skip the number.

## Terminology stability

- Choose one term per concept and use it everywhere, including headings and tables.
- Define once, at first use, in the register the reader needs.
- Keep a style sheet for a doc set: preferred term, rejected synonyms, capitalization, code-span rules.
- Do not rename a product concept in prose because the sentence reads better; rename it in the glossary or not at all.

## Lists and tables

Lists are for parallel, scannable items. They are not for reasoning.

- Ordered list: sequence, priority, or steps.
- Unordered list: options, components, requirements of equal weight.
- Table: repeated fields across items.
- Prose: causality, trade-offs, and argument.

If a list item needs a paragraph to explain it, the list is the wrong shape. Use subsections.

## Emphasis

- Use bold for interface labels and critical warnings, not for rhythm.
- Do not bold whole sentences.
- Use code spans for identifiers and commands, not for emphasis.
- One warning per dangerous action, placed before it.

## Readability checks

- Average sentence length is not the goal; variance around meaning is.
- The longest sentence should be the one that must stay together.
- No paragraph should require re-reading to find its subject.
- Every pronoun has one antecedent.
- Every "this" or "it" at paragraph start refers to the previous sentence's subject or is replaced by a noun.

## Before and after

Flat:

> The system processes requests. It validates the input. It writes to the database. It returns a response. The response includes the id. The id is generated by the database.

Prosaic:

> The system validates the request, writes the row, and returns the database-generated id. Validation failures return `422` before any write occurs.

The second version preserves the facts and uses one causal sentence plus one conditional sentence. It is shorter because the structure follows the mechanism.
