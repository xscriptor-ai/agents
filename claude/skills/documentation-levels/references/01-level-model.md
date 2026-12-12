# The Five-Level Documentation Model

This reference defines each level precisely: what it contains, what it must not contain, when it is done, and how it fails. The levels are a decision tool, not a filing convention. Two documents can live in the same folder and belong to different levels.

## L0 — Code-adjacent documentation

L0 is documentation read in the editor, next to the code it explains. It includes identifiers, types, docstrings, comments, assertions, and inline examples.

**Job.** Explain why the code is the way it is, and make the contract usable without leaving the file.

**Contains**

- Names that state intent: `retryable_errors`, `max_open_connections`, `parse_header_or_none`.
- Docstrings for public functions, types, and modules: purpose, parameters, returns, raised errors, side effects, invariants.
- Comments for non-obvious decisions: workarounds with a link, ordering constraints, unsafe blocks with a safety argument, regex intent, performance choices.
- Inline examples that run as tests where the language supports it.
- Invariant notes: what must remain true across edits.

**Must not contain**

- A retelling of the next line (`i += 1  # increment i`).
- API tutorials, architecture history, or product positioning.
- Stale TODOs with no owner or date.

**Done when**

- A maintainer can change the unit without asking the author.
- The public surface is usable from the docstring alone.
- Every non-obvious branch has a stated reason.

**Failure modes**

- Comment rot: the comment describes an older implementation.
- Decorative comments that add words without reducing risk.
- Docstrings that list parameter names without types, units, defaults, or constraints.
- Hidden invariants: the code depends on a condition no one wrote down.

## L1 — Module or package documentation

L1 documents a boundary: what the package exposes, how to configure it, what it promises, and what it refuses.

**Job.** Let a developer decide whether and how to integrate the unit without reading all of its code.

**Contains**

- Package README or module docstring: purpose, install, minimal usage, links.
- Public surface summary: exported names, entry points, events, hooks.
- Configuration table: keys, types, defaults, allowed values, environment variables, precedence.
- Compatibility: supported versions, platforms, deprecations, migration notes.
- Changelog fragments or release notes scoped to the unit.
- Stability statement: what is public, what is internal, what may change.

**Must not contain**

- Repository-wide setup instructions (that is L2).
- End-user task guides (that is L3).
- Design deliberation that belongs in an ADR (L2/L4).

**Done when**

- A developer can integrate the unit from the package docs alone.
- Every configuration key is documented with a default and a failure mode.
- The public surface is distinguishable from internals.

**Failure modes**

- The README is a copy of the repository README and mentions directories the package does not own.
- Configuration is documented by example only; defaults and precedence are missing.
- The stability promise is implicit, so every release becomes a breaking-change debate.

## L2 — Project or repository documentation

L2 documents the repository as a working system: how to build it, test it, run it, deploy it, and change it.

**Job.** Bring a new contributor or operator to a working environment and a correct mental model of the project structure.

**Contains**

- Root README: what the project is, who it serves, the shortest path to running it.
- Setup and development guide: prerequisites, install, build, test, lint, run locally.
- Architecture overview: components, boundaries, data flow, external dependencies.
- ADRs: context, decision, alternatives, consequences.
- CONTRIBUTING: branch and review conventions, commit style, release process.
- Operational runbooks: symptoms, diagnosis, mitigation, rollback, escalation.
- License, security policy, support policy.

**Must not contain**

- Complete API reference (link to L3).
- Marketing copy or roadmap promises the project cannot keep.
- Secrets, internal hostnames, or personal data.

**Done when**

- A new contributor can open a working pull request from a clean machine.
- An operator can perform the documented routine tasks without asking.
- Decisions have a visible record with dates.

**Failure modes**

- The README lists features but not the five commands needed to start.
- Setup instructions depend on undocumented local state.
- Architecture diagrams describe an older deployment.

## L3 — Product or user documentation

L3 is documentation for people using the product or integrating with it, organized by task.

**Job.** Let a reader complete a task, verify the result, and recover from the likely failures.

**Artifacts and their distinct jobs**

| Artifact | Job | Success test |
|---|---|---|
| Tutorial | Teach a first, complete experience | The reader finishes something real |
| How-to guide | Solve one named problem | The reader's problem is gone |
| Reference | State facts precisely | Every parameter, default, error, and limit is findable |
| Explanation | Build understanding | The reader can predict behavior |

Reference pages should be generated where the source of truth can produce them: OpenAPI from annotated handlers, CLI help from the parser, schema docs from migrations, error catalogs from error types. Hand-maintained reference is a drift risk with no upside.

**Must not contain**

- Build and release instructions for contributors (L2).
- Internal implementation rationale (L4).
- Tutorial narration inside reference tables.

**Done when**

- Each published surface has a reference entry and at least one task path.
- Procedures include prerequisites, steps, expected result, and verification.
- Common failures have symptoms and remedies.
- Version applicability is stated.

**Failure modes**

- The quickstart skips authentication and fails at step three.
- Reference documents internal names that users never see.
- Tutorials hardcode a version that the product no longer supports.

## L4 — Formal or durable documentation

L4 records decisions and claims that must survive staff changes and audits: design documents, RFCs, specifications, whitepapers, security and compliance documents, and papers.

**Job.** Make a claim or decision reviewable: state scope, evidence, alternatives, and consequences so a reviewer can accept or reject it without reconstructing the context.

**Contains**

- Problem and scope: what is decided, what is excluded.
- Evidence: measurements, references, reproduction steps, data sources.
- Alternatives and trade-offs, including the rejected ones and why.
- Decision, owners, and date.
- Consequences: operational, security, cost, compatibility, migration.
- Review date and conditions that would reopen the decision.

**Must not contain**

- Unsupported assertions presented as fact.
- Instruction sequences that belong in L3.
- Motivational framing, ornamental metaphor, or conclusions that restate the abstract.

**Done when**

- A reviewer can reproduce the evidence and audit the decision.
- The document names what would falsify or supersede it.
- Ownership and review date are explicit.

**Failure modes**

- The design doc is a feature announcement with no alternatives.
- The paper reports numbers without the method that produced them.
- The specification describes behavior that the implementation does not have.

## How the levels interact

- **Downward links.** L3 and L4 link to the L0 and L1 facts they rely on; they do not copy signatures or defaults.
- **Upward synthesis.** L1 summarizes the public contract that L0 defines; L2 explains how the parts fit; L3 turns behavior into tasks; L4 justifies the choices.
- **Promotion.** When two higher levels need the same fact, extract it to the lowest level that can own it and link from both.
- **Demotion.** When a higher-level document starts restating code, replace the restatement with a generated reference or a link.
- **Diataxis mapping.** L3 uses Diataxis (tutorial, how-to, reference, explanation). L1 and L2 are not Diataxis categories; they are repository roles.

## Choosing a level under pressure

Ask three questions in order:

1. **Who will read it next?** A maintainer in the file (L0), an integrator (L1), a contributor or operator (L2), a user (L3), a reviewer or auditor (L4).
2. **What decision does the reader need to make?** Change the code, adopt the package, run the project, complete the task, accept the claim.
3. **What is the smallest artifact that supports that decision?** Write that artifact and link to the rest.

If two answers conflict, split the artifact. One document cannot serve two levels without one audience paying for the other.
