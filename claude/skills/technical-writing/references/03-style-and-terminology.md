# Style and Terminology

Technical style is a tool for reducing the reader's work. This reference covers voice, word choice, terminology, numbers, punctuation, warnings, and accessible language. It is a set of defaults, not a law; the project's style guide wins when it exists.

## Voice

- **Second person, present tense, active voice** for procedures: "Run the migration." "The command writes the report to `out/`."
- **Third person** when the actor is the system and the reader is not: "The scheduler retries the job after 30 seconds."
- **Passive voice** when the actor is unknown or irrelevant: "The cache is cleared on restart." Do not ban it; use it deliberately.
- **Imperative mood** for steps. Do not use "you should" when "run" is meant.
- **Plain register**. Contractions are acceptable in tutorials and explanations; use them consistently within a page.
- **No first person** unless the docs have a clear authorial voice or the genre is a blog or note.

## Sentences and paragraphs

- Keep the subject and verb close. If a sentence opens with three prepositional phrases, restructure it.
- One instruction per sentence. Split a sentence that contains "and then".
- Keep paragraphs to three to five sentences in procedures; longer is acceptable in explanations.
- Front-load the condition: "If the token is expired, reissue it" beats "Reissue the token if it is expired" only when the condition is the main point. Choose by emphasis.
- Do not use rhetorical questions in reference or procedures.
- Do not start a sentence with "There is" or "There are" when a real subject exists.
- Avoid nominalizations: "configure" beats "perform the configuration of".

## Word choice

| Prefer | Avoid | Why |
|---|---|---|
| use | utilize, leverage | Shorter and clearer |
| start | initiate, commence | Plain |
| set up | provision, instantiate | Unless that is the product term |
| delete, remove | purge, obliterate | Match the UI and the API |
| check | verify, validate | Unless validation is the technical action |
| allow | enable | "Enable" implies a switch; "allow" implies permission |
| must | is required to | Direct |
| can | is able to | Shorter |
| because | due to the fact that | Wordy |
| now | at this point in time | Wordy |

Do not use "simply", "just", "obviously", "of course", or "easy". They tell the reader that failure is their fault.

## Terminology

- One concept, one term. Choose `sign in` or `log in`, not both. Choose `repository` or `repo`, not both in the same page.
- Use the product's UI labels exactly. If the button says "Save changes", write "Save changes".
- Define jargon on first use. Do not define it again.
- Expand abbreviations on first use unless the audience is certain to know them.
- Keep acronyms consistent: `API`, not `Api`.
- Distinguish related terms explicitly: token versus key, project versus workspace, organization versus account.
- Build a style sheet for a doc set:

| Term | Decision | Note |
|---|---|---|
| sign in | verb | Two words |
| sign-in | adjective | Hyphenated |
| email | noun | No hyphen |
| API key | noun | Two words, `API` capitalized |

## Capitalization and headings

- Use sentence case for headings unless the project uses title case.
- Do not capitalize a common noun just because it is important: "the dashboard", not "the Dashboard", unless it is a product name.
- Keep heading levels in order. Do not use a heading for a single sentence.
- Make headings descriptive: "Configure the database" beats "Configuration".
- Avoid question headings in reference; use them in FAQs only.

## Numbers, units, and dates

- Spell out zero through nine in prose; use numerals for 10 and above, unless the project style says otherwise.
- Use numerals for measurements, versions, and data: "3 GB", "v2.4.1", "5 requests".
- Use a non-breaking space or a normal space consistently between value and unit as the style dictates.
- Use ISO 8601 for dates in technical content: `2026-12-10`. Avoid ambiguous formats like `12/10/26`.
- State the time zone for times, preferably UTC plus the local zone.
- Use the metric system by default; include imperial in parentheses when the audience needs it.
- Use "percent" in prose and `%` in tables and charts, consistently.
- Use "million" and "billion" carefully across locales; `1,000,000` is unambiguous.

## Punctuation

- Use the serial comma when it prevents ambiguity.
- Use one space after a period.
- Use the em dash sparingly. Do not use it to replace a colon or a period.
- Use parentheses for asides, not for essential instructions.
- Use code font for identifiers, commands, filenames, paths, and values.
- Use straight quotes in code; use curly quotes in prose only if the project does.
- Avoid exclamation marks. A warning is not more urgent because it shouts.

## Warnings and notes

Use a consistent severity vocabulary:

| Label | Meaning | Placement |
|---|---|---|
| Warning | Risk of data loss, cost, or irreversible change | Before the action |
| Caution | Risk of a failed task or misconfiguration | Before the action |
| Note | Useful context that can be skipped | Near the relevant step |
| Tip | Optional efficiency | After the step |

A warning must state:

1. What can happen.
2. How likely or under what conditions.
3. How to avoid it or recover.

Do not use a warning for a preference. Do not put a warning after the command it was supposed to protect.

## Links

- Link text describes the destination: "installation guide" not "here".
- Do not link the same destination twice on one page with different text.
- Prefer relative links inside the doc set so they survive domain changes.
- Open external links in the same tab unless the site's convention says otherwise.
- Check anchors when linking to a section.
- Do not link to a page that is about to be removed; update the link.

## Code and UI text

- Use code font for anything the reader types, sees as an identifier, or copies.
- Use angle brackets for placeholders: `<project-id>`. Explain each placeholder.
- Use bold for UI labels only if the style guide says so; otherwise use quotes or code font.
- Do not translate code, flags, or identifiers.
- Preserve case in identifiers: `getUser`, not `GetUser`.

## Accessible language

- Use short sentences and common words for instructions.
- Avoid directional language that assumes sight or a mouse: "Select the gear icon in the upper right" is better than "click the icon on the right".
- Provide text alternatives for meaning carried by images, color, or position.
- Use real lists and tables; do not fake them with line breaks.
- Write link text that stands alone.
- Expand abbreviations and define jargon.
- Keep line length readable; avoid wide tables that require horizontal scrolling.
- Test with a screen reader for critical procedures.

## Inclusive language

- Use gender-neutral language unless the person's gender is known and relevant.
- Avoid idioms that do not translate: "piece of cake", "ballpark figure", "sanity check".
- Avoid violent or ableist metaphors: "kill the process", "cripple the service", "blind spot".
- Use "allowlist" and "denylist" instead of "whitelist" and "blacklist".
- Refer to people by role, not by stereotype.
- Avoid "normal" as a judgment; specify the condition.

## Style guide structure

A project style guide should be short and enforceable:

1. Voice and person.
2. Heading and capitalization rules.
3. Terminology table.
4. Numbers, dates, and units.
5. Warnings and notes.
6. Code and UI conventions.
7. Link and accessibility rules.
8. Preferred and avoided words.

Keep rules testable. A rule that cannot be checked by a linter or a reviewer is a suggestion.

## Checklist

- [ ] Voice, tense, and person are consistent.
- [ ] One concept has one term across the set.
- [ ] UI labels and identifiers match the product exactly.
- [ ] Numbers, dates, and units follow one convention.
- [ ] Warnings precede the action and state recovery.
- [ ] Link text describes the destination.
- [ ] Code and placeholders are formatted and explained.
- [ ] Language is accessible and inclusive.
- [ ] No emojis and no generic AI lexicon.
