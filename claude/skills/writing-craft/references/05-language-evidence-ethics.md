# Language, Evidence, and Ethics

Prose can be elegant and still be dishonest. This reference covers the non-negotiable part of writing: how to handle sources, quotations, claims, attribution, accessibility, and the use of AI assistance without deceiving the reader.

## Evidence discipline

### Claims and support

Every factual claim needs one of four supports:

1. **A primary source** - data, a document, an experiment, a log, a statute.
2. **A credible secondary source** - a peer-reviewed paper, a standards body, an official manual.
3. **Direct observation** - something the writer or the reader can verify.
4. **An explicit label** - `[UNVERIFIED]`, `[ESTIMATE]`, `[CITATION NEEDED]`.

If none of these is available, the sentence is an opinion. Write it as one, or cut it.

### Uncertainty

Hedging is information when it is calibrated and noise when it is uniform.

- "The treatment reduced symptoms by 4 points (95% CI 1-7)" is precise.
- "The treatment may potentially have some effect" is noise.
- "We did not observe a difference" is not the same as "there is no difference".
- "The data suggest" is honest when the design cannot support causation.

Never use uncertainty to avoid a conclusion the evidence supports. Never use confidence to hide a limitation.

### Numbers

- Keep precision consistent. Do not report 47.3% next to "about half".
- State the denominator. A rate without a base is not a rate.
- Distinguish percentage points from percent change.
- Report units, currency, time zone, and sample size where they matter.
- Recompute arithmetic before publishing. Check totals, averages, and conversions.
- Do not round in a way that changes the decision.

### Sources

- Prefer primary sources. If you cite a secondary source for a primary claim, say so.
- Check that the source exists, is accessible, and supports the specific claim. A real citation attached to the wrong claim is still fabrication.
- Do not cite a paper you have not read to support a claim you cannot verify. Mark it for the author instead.
- Check retractions and corrections for clinical or high-stakes claims.
- Date the source when currency matters. A 2019 benchmark is not a 2026 benchmark unless the system is unchanged.

## Citations

### Principles

- Cite the source that carries the claim, not the most prestigious related work.
- Cite the original, not a later summary, unless you are explicitly relying on the summary's interpretation.
- Every citation in the text must appear in the reference list, and every entry must be cited.
- Match the venue's style exactly: author-date, numeric, footnote, or a specific journal format.
- Include a DOI, URL, or accession number when the venue allows it.
- For datasets and software, cite the version and the archive.

### Placeholders

When the source is unknown, do not guess. Use a placeholder that tells the author exactly what is missing:

- `[CITATION NEEDED: RCT of X in adults, 2020 or later]`
- `[VERIFY DOI]`
- `[SOURCE: internal benchmark, date and hardware]`

A placeholder is honest. A fabricated citation is misconduct.

## Quotation and attribution

- Quote exactly. Preserve spelling, punctuation, and emphasis unless you mark a change with brackets or ellipses.
- Attribute quotations to the speaker and the occasion.
- Do not stitch fragments into a meaning the source did not have.
- Do not use a quotation to imply endorsement it does not carry.
- For interviews, confirm the wording and the conditions (on the record, anonymous, paraphrased).
- For creative nonfiction, reconstructed dialogue must be labeled when the genre requires it.
- Do not reproduce copyrighted text beyond fair use or the license terms. Link to the source instead.

## Plagiarism and originality

- Do not present another person's words, structure, data, or idea as your own.
- Paraphrase means restating the idea in your own structure, with attribution. Swapping synonyms is still plagiarism.
- Self-plagiarism matters: reusing prior text without disclosure can violate publication terms.
- AI-generated text can reproduce training data. Verify originality for anything published.
- When adapting existing text, keep the license and attribution requirements.

## Authorship and credit

- Authorship is earned by substantial contribution, not by seniority or funding.
- Do not invent author contributions, affiliations, or acknowledgments.
- List AI assistance according to the venue's policy; do not list a model as an author.
- Preserve contributor names, pronouns, and affiliations exactly.
- For translations, credit the translator and note the source edition.

## AI assistance disclosure

Policies differ by venue and employer. The safe rules:

- Follow the applicable policy first.
- Disclose substantive AI assistance when the venue requires it.
- Do not present generated citations, data, or quotations as verified.
- Do not use AI to impersonate a person or to fabricate an interview.
- Keep a record of prompts and outputs when the work is auditable.
- The human author remains responsible for every claim.

## Accessibility

Writing that cannot be read by the intended audience has failed, regardless of quality.

- Use heading levels in order; do not skip from H1 to H3.
- Write link text that describes the destination. "Download the report (PDF)" beats "click here".
- Provide alt text for images that carry information. Decorative images get empty alt text.
- Do not rely on color alone to convey meaning.
- Use real tables for tabular data, with header rows.
- Expand abbreviations on first use; define jargon.
- Prefer short sentences and common words for instructions, especially for safety-critical content.
- Provide captions or transcripts for audio and video.
- Keep line lengths and paragraph sizes readable.
- Test with a screen reader when the format allows it.

## Privacy and security

- Do not publish secrets, tokens, private keys, internal hostnames, or personal data in examples.
- Redact sensitive fields in screenshots and logs.
- Obtain consent before quoting private communications.
- Follow data protection rules for personal data: purpose, minimization, retention, and access.
- When in doubt, use synthetic data that preserves the shape of the real case.

## Language and translation

- Write in the language of the request unless the user specifies otherwise.
- Keep identifiers, code, citations, and quoted material in their original form.
- Do not translate proper nouns, gene names, or legal terms without the established equivalent.
- Preserve the source's register and ambiguity when translating literature; do not smooth it into generic prose.
- Note the edition or version translated.
- Avoid false friends and machine-translation calques. Verify domain terminology.

## Harm and boundaries

- Do not write content designed to defraud, impersonate, harass, or evade safety systems.
- Do not fabricate evidence for a conclusion the user wants.
- Do not ghostwrite a peer review or an academic work in a way that violates the venue's integrity rules.
- Do not produce instructions for serious harm. Offer a safe alternative that serves the legitimate part of the request.
- When declining, be brief and concrete. Do not lecture.

## Checklist

- [ ] Every factual claim has a support or an explicit label.
- [ ] Uncertainty is calibrated, not uniform.
- [ ] Numbers have denominators, units, and consistent precision.
- [ ] Citations exist, are accurate, and match the text.
- [ ] Quotations are exact and attributed.
- [ ] No plagiarism, including self-plagiarism.
- [ ] AI assistance is disclosed where required.
- [ ] Accessibility structure is sound.
- [ ] No secrets or personal data in examples.
- [ ] Language and translation preserve meaning and register.
