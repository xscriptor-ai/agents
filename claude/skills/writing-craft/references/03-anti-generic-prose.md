# Anti-Generic Prose

Model-generated prose has a recognizable accent. It is not one tell but a cluster: the same openings, the same transitions, the same balanced constructions, and the same reluctance to commit. This reference catalogs those patterns and shows how to replace them with prose that sounds written by someone who was there.

No list can cover every model or every language. Treat these as symptoms, not rules. The goal is not to avoid a banned word; it is to remove the habits that make the text interchangeable.

## The cluster

Generic prose tends to be:

- **Smooth** - every transition softened, every claim balanced, no sharp edges.
- **Symmetric** - ideas arrive in threes, paragraphs mirror each other, every advantage has a matched disadvantage.
- **Self-aware** - the text comments on its own structure or on the act of writing.
- **Over-explained** - the obvious is stated, then restated in simpler terms.
- **Under-committed** - "can", "may", "often", and "in many cases" where the evidence supports a direct claim.
- **Adjective-heavy** - importance is asserted instead of demonstrated.
- **Metaphor-dependent** - a single figure of speech is stretched across pages.
- **Emotionally generic** - wonder, awe, and "powerful" in place of specific feeling.

## Opening tells

| Pattern | Why it fails | Rewrite move |
|---|---|---|
| "In today's fast-paced world..." | Says nothing; dates instantly | Open with the concrete situation or the claim |
| "In recent years, X has gained significant attention" | Empty trend claim | State who changed what, or drop it |
| "Imagine a world where..." | Delays the point; often condescending | Start with what exists |
| "Have you ever wondered...?" | Rhetorical question as runway | Answer the question instead |
| "X is more than just a Y" | The "not just" reveal | Say what X is |
| "Let's dive in" | Tour-guide voice | Begin the argument |
| A dictionary definition | Generic opening for an essay | Start with the problem the definition solves |

## Transition tells

- "Moreover", "Furthermore", "Additionally", "In addition" as the default glue. Use a period and let the next claim stand on its own.
- "It is important to note that" - usually removable.
- "It is worth mentioning that" - either mention it or do not.
- "That being said" - a hedge that weakens the previous sentence.
- "At the end of the day" - signals a summary that will add nothing.
- "In conclusion", "To sum up", "Overall" - cut the summary; end on the last real point.
- "This raises the question" - ask the question directly.

## Sentence-level tells

- **The rule of three**: "fast, flexible, and secure"; "plan, build, and ship". A triad can be useful, but when every list has three items, the pattern is visible.
- **"Not only X but also Y"**: inflated coordination. Use "and" or split the sentence.
- **"From X to Y"**: "from beginners to experts", "from startups to enterprises". Usually a false continuum.
- **"It is not just A; it is B"**: a reveal that pretends to be profound. State B.
- **"Whether you are a X or a Y"**: an address to everyone that resonates with no one.
- **"The world of X"**: "the world of finance", "the world of software". Concrete nouns do not need a world.
- **"A testament to"**: empty significance. Say what it demonstrates.
- **"Underscores the importance of"**: asserts importance instead of showing it.
- **"Plays a crucial role"**: usually interchangeable with "is".
- **"Navigating the landscape"**: a metaphor that carries no information.
- **"Unlock the power of"**: marketing register in technical clothing.
- **"Seamless", "robust", "powerful", "cutting-edge", "state-of-the-art"**: evidence-free adjectives. Replace with the property and its measurement.
- **"Delve", "leverage", "utilize", "facilitate"**: Latinate padding where "look", "use", and "help" are clearer.

## Structure tells

- **Symmetrical sections**: every section has the same length and shape regardless of importance. Rank by consequence.
- **The obligatory counterpoint**: a "challenges" section that lists generic difficulties to appear balanced.
- **The recap paragraph**: a summary after every section, then a summary of summaries.
- **The listification of reasoning**: arguments broken into bullets that lose their logical connection.
- **The false menu**: "Option A... Option B... Option C..." with no recommendation.
- **The hedge sandwich**: claim, three qualifications, claim again. State the claim with its real condition.
- **The conclusion that introduces**: new material in the conclusion, usually a call to action that was not earned.

## Voice tells

- **Over-politeness**: "I'd be happy to help", "Great question". Remove in written deliverables.
- **Apology loops**: "I'm sorry, but I can't..." repeated instead of one clear boundary.
- **False enthusiasm**: "exciting", "amazing", "incredible" applied to ordinary facts.
- **Moralizing**: telling the reader what to feel or what is right instead of showing the stakes.
- **Meta-commentary**: "In this article, I will...", "As we have seen...", "Let's explore...".
- **Uniform empathy**: "This can be challenging" without naming the challenge.

## Rewrite patterns

| Generic | Specific |
|---|---|
| "The tool is powerful and easy to use." | "The tool converts a 4 GB log in 12 seconds and needs one flag." |
| "This may improve performance in some cases." | "This cuts p95 latency by 40 ms on reads that miss the cache." |
| "In today's digital landscape, security matters." | "A leaked token gives an attacker the same access as the user." |
| "The results were promising." | "The treatment reduced the primary score by 6 points (95% CI 2-10)." |
| "She felt a mix of emotions." | "She laughed, then checked the door twice before sitting down." |
| "The city was bustling with energy." | "A bus idled outside the bakery; two men argued over a parking space." |
| "This is a game-changer for the industry." | "The change removes the manual export step for every customer." |

The rewrite is not always shorter. It is always more specific.

## Personality without gimmicks

A distinctive voice is not a set of catchphrases. It is a consistent way of selecting and judging:

- **Choose a side.** A recommendation is more useful than a menu.
- **Use a concrete opening.** A scene, a number, a command, a contradiction.
- **Allow asymmetry.** Not every section needs a counterpart; not every list needs three items.
- **Keep one metaphor.** Use it once, then return to literal language.
- **Let a short sentence land.** Emphasis comes from contrast, not from adverbs.
- **Be willing to say "I don't know".** It is more authoritative than a fabricated hedge.
- **Use precise verbs.** "Cut", "split", "rename", "revert" beat "optimize", "enhance", "improve".
- **Respect the reader's intelligence.** Do not explain the joke, the metaphor, or the obvious consequence.

## Genre exceptions

- **Reference documentation** may use repetition and parallel structure because predictability helps scanning. Avoid the AI lexicon, but keep the format regular.
- **Scientific writing** uses conventional hedging and passive voice because the genre values reproducibility over personality. The anti-pattern is empty hedging, not calibrated uncertainty.
- **Literary dialogue** may use fragments, interruptions, and nonstandard grammar because the voice is the character's. Do not "correct" these.
- **Translation** must preserve the source's cadence and defects where they are meaningful. Do not smooth everything into generic English.

## Detection pass

Run this on a draft that feels off:

1. Search for the lexicon: delve, leverage, robust, seamless, tapestry, landscape, realm, journey, testament, underscore, pivotal, meticulous, comprehensive, game-changer.
2. Search for the transitions: moreover, furthermore, additionally, in conclusion, it is important to note.
3. Search for the triads and the "not only" construction.
4. Mark every sentence that could appear in any article on any topic. Rewrite or delete it.
5. Check the first sentence of every paragraph. If they form a generic essay outline, rebuild the spine.
6. Check the ending. If it summarizes, cut it and end on the previous point.
7. Read the first and last paragraph together. If they say the same thing, the piece has one paragraph of content.

## Checklist

- [ ] No generic opening or runway.
- [ ] No empty transition glue.
- [ ] No lexicon padding or evidence-free adjectives.
- [ ] Lists and triads are used because the content is parallel, not by default.
- [ ] The writer commits to claims the evidence supports.
- [ ] Metaphor is used once and dropped.
- [ ] No meta-commentary or false enthusiasm.
- [ ] Concrete details replace generic emotions.
- [ ] The ending lands on a real point, not a summary.
