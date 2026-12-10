# Instructions and Reference

Procedures and reference pages carry most of the practical value in a documentation set. This reference covers how to write steps that succeed, reference that answers a lookup, and examples that do not lie.

## Procedures

### Before the first step

A procedure fails before it starts if the reader is not ready. State:

- **Goal** - what the reader will have when done.
- **Audience** - role and assumed knowledge.
- **Prerequisites** - software, versions, accounts, permissions, network access, and prior steps.
- **Time and risk** - expected duration, cost, and whether the operation is reversible.
- **Backup** - what to save before a destructive change.

If the prerequisites are long, link to a setup page and keep the procedure focused.

### Step design

- One action per step. If a step contains "and", check whether it is two steps.
- Start with the verb: "Run", "Open", "Set", "Verify".
- Show the exact command, path, or UI location. Do not paraphrase a command.
- Show the expected result after the step when it confirms success.
- Put warnings before the step they protect, not after.
- Use numbered lists for sequences, bullets for options.
- Keep the reader oriented: "In the left pane, select..." rather than "Select...".
- Do not use "simply", "just", or "obviously". If it were simple, the page would be shorter.

### Commands

- Use a code block with the correct language.
- Show the prompt only when it matters; otherwise make the command copy-pasteable.
- Include required flags and a realistic value. Use placeholders that are obviously placeholders: `<project-id>`, `${TOKEN}`.
- State the working directory when the command depends on it.
- Show the expected output in a separate block, trimmed to what matters.
- Note the shell when it matters (bash, zsh, PowerShell, cmd).
- Pin versions in install commands when behavior changes across versions.

### Verification

Every procedure ends with a check:

- A command with expected output.
- A UI state.
- A log line.
- A request and response.
- A test the reader can run.

Without verification, the reader does not know whether the procedure worked, and support cannot tell where it failed.

### Failure modes

Add a troubleshooting section for the errors a reader is likely to hit:

| Symptom | Likely cause | Fix |
|---|---|---|
| `403 Forbidden` on push | Token lacks `write:packages` | Reissue the token with the scope |
| `connection refused` on port 5432 | Database not started | Start the service and check the port |
| Build fails after upgrade | Lockfile out of date | Regenerate the lockfile |

Use the exact error text the reader will see. Do not invent error messages.

## Reference pages

A reference page is optimized for lookup, not for reading.

### Structure

- One page per resource or command group.
- A stable URL and a predictable title.
- A short description at the top: what it is and when to use it.
- A signature or syntax block.
- A table of parameters, fields, or flags.
- Return values, response codes, and errors.
- One minimal example, plus links to fuller guides.
- Version notes and deprecations.

### Parameters and fields

| Column | Content |
|---|---|
| Name | Exact identifier, in code font |
| Type | String, integer, boolean, object, enum |
| Required | Yes or no |
| Default | The actual default, not "none" when a default exists |
| Constraints | Range, length, format, allowed values |
| Description | What it does, not what it is called |

Rules:

- Document every public parameter. An undocumented parameter is a support ticket.
- State units and time zones.
- State nullability and empty-value behavior.
- State whether the field is deprecated and what replaces it.
- Keep enum values exhaustive and in a stable order.

### API reference

- Base URL and versioning.
- Authentication and required scopes.
- Request method, path, and content type.
- Path, query, header, and body parameters.
- Response schema with field types.
- Error format and status codes, with the actual error codes.
- Rate limits and pagination.
- Idempotency and retry behavior.
- A complete request and response example.
- A link to an OpenAPI or schema source when one exists.

Do not hand-write a reference that can be generated from a schema. Generate it and review the output for descriptions and examples.

### Errors

An error page is documentation, not an apology. For each error:

- The exact message or code.
- What triggered it.
- What the reader should check.
- How to fix it.
- Whether retrying is safe.

Group errors by cause, not by module, when the reader experiences them by cause.

## Code examples

- Complete enough to run. Include imports, setup, and cleanup when they are not obvious.
- Minimal for the point being made. Do not include unrelated configuration.
- Consistent naming across the page: `user`, `order`, `project`, `token`.
- Realistic values, not `foo` and `bar`, except in grammar examples.
- Expected output shown when it confirms behavior.
- No secrets. Use placeholders and say how to supply them.
- Test the example in CI when possible.
- Keep the example and the prose in sync; if the example changes, the text usually changes too.

## Tutorials

A tutorial is a controlled learning experience.

- One path, no choices. Save alternatives for how-to guides.
- State what the reader will build and what they need.
- Start with a working state as early as possible.
- Explain enough to prevent cargo-culting, not enough to become a textbook.
- End with a result the reader can see and a next step.
- Test the tutorial from a clean environment before publishing.

## How-to guides

A how-to solves a real task for a competent reader.

- Name the task in the title: "Rotate an API key", not "API keys".
- Assume the reader knows the basics; link to them instead of reteaching.
- Offer the standard path, then alternatives when they are legitimate.
- Include verification and rollback for risky tasks.
- Keep it focused. If it grows into a tutorial, split it.

## Checklist

- [ ] Goal, audience, prerequisites, and risk are stated.
- [ ] One action per step, verb first.
- [ ] Commands are exact, complete, and copy-pasteable.
- [ ] Expected output is shown where it confirms success.
- [ ] Warnings precede the protected step.
- [ ] Verification ends the procedure.
- [ ] Failure modes cover the likely errors.
- [ ] Reference covers every public parameter and error.
- [ ] Examples are tested and consistent with the prose.
- [ ] No emojis and no generic AI phrasing.
