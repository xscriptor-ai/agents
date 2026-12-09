# Incremental Refactoring: Characterization, Strangler, Extraction

Scope: executing structural change in a Rust codebase safely. Covers preconditions, characterization tests, the strangler pattern in-process, module-to-crate extraction, commit strategy, codemods, dependency cleanup, rollback, and worked examples. The goal is a refactor that lands in small, reviewable, reversible steps and never mixes behavior change with structure change.

## Preconditions

- Working tree clean; branch up to date; CI green on the base commit. A refactor on top of a red build cannot distinguish new breakage from old.
- A reproducible build and test command: `cargo test --workspace`, `cargo nextest run`, plus the project's feature/target matrix.
- Characterization coverage at the boundary you are about to move. If none exists, write it first.
- A named goal and a boundary: which dependency edge is removed, which module becomes a crate, which API becomes stable. If you cannot state it in one sentence, stop and plan.
- A rollback path: the old path stays until the new path is proven, and the change is behind a flag or a facade when it reaches production.

## Characterization Tests

Characterization tests pin existing behavior, including behavior you consider wrong. Fix behavior in a separate, explicit change.

- Snapshot the public output: `insta` for structured values, golden files for serialized formats, `expect_test` for formatted text.
- Property tests for invariants that must survive: `proptest` with round-trip and idempotence properties.
- Concurrency: `loom` for lock-free structures, deterministic schedulers for task orchestration; record observed interleavings as tests where feasible.
- Macros: `trybuild` for compile-pass/compile-fail diagnostics; snapshot `cargo expand` output for procedural macros when the expansion is the contract.
- Error surfaces: assert error kinds and `source()` presence, not exact strings, unless strings are documented.
- Performance: a benchmark baseline (criterion/divan) before touching hot paths; refactors that regress throughput are not free.

```rust
#[test]
fn invoice_totals_are_stable() {
    let invoice = fixture_invoice();
    insta::assert_json_snapshot!(invoice.totals());
}
```

Keep characterization tests small and fast; the full suite runs on every step.

## The Strangler Pattern in Rust

In-process strangling is the default for large modules and services:

1. Define the target interface (trait or concrete type) at the boundary.
2. Implement the new path beside the old path; route a tiny slice of callers to it.
3. Add a switch (config flag, trait object choice at composition time) if the cutover must be gradual in production.
4. Run both paths in tests (and optionally shadow-run in production) and compare outputs.
5. Migrate callers incrementally; keep the old path compiling until the last caller moves.
6. Delete the old path, the switch, and the compatibility shims in one focused change.

Rust specifics:

- During coexistence, a small facade enum can dispatch old/new without infecting callers:

```rust
pub enum Backend {
    Legacy(LegacyStore),
    Next(NextStore),
}

impl Store for Backend {
    fn load(&self, id: Id) -> Result<Item, StoreError> {
        match self {
            Self::Legacy(s) => s.load(id),
            Self::Next(s) => s.load(id),
        }
    }
}
```

- Choose the backend once in `main`/composition root; do not read a global flag deep in the call stack.
- Keep feature flags out of domain logic; pass a chosen implementation instead.

## Module-to-Crate Extraction

A reliable sequence:

1. Add characterization tests for the module's public behavior.
2. Create the new crate (`cargo new --lib crates/foo`) and add it to the workspace.
3. `git mv` the module files into the crate; keep the old path as a re-export shim:

```rust
// old crate, temporary shim
pub use foo::{Foo, FooError};
```

4. Make the new crate's API explicit: `pub(crate)` becomes private, `pub` only for real consumers. Add `#![deny(missing_docs)]` if the crate is public.
5. Fix visibility and error types at the new boundary; map errors rather than leaking the old crate's types.
6. Update call sites mechanically; let the compiler drive.
7. Remove the shim once no callers use the old path; run `cargo machete`/`cargo shear` to catch leftover dependencies.
8. Add the dependency-direction test and docs before declaring done.

Extraction smells that mean "stop":

- The new crate needs half of the old crate's internals: the boundary is in the wrong place.
- The new crate and the old crate depend on each other: merge them or extract the shared contract into a third crate.
- The new crate needs a huge feature matrix to compile: the split is by file type, not capability.

## Commit Strategy

- Separate mechanical changes from behavioral changes. Reviewers can skim renames and focus on semantics.
- Keep commits buildable. If a move requires a follow-up fix, squash them before the PR.
- Use `git mv` and `git diff -M` to preserve history and make reviews readable.
- Do not mix dependency upgrades, formatting sweeps, and refactors. Each has its own failure mode.
- One PR per boundary. A PR that "reorganizes the workspace" and "fixes a bug" cannot be reviewed or reverted safely.
- Run `cargo fmt` and `cargo clippy` after each mechanical step; formatting noise hides real changes.

## Codemods and Tooling

| Task | Tool |
|---|---|
| Edition migration | `cargo fix --edition`, reviewed hunk by hunk |
| Lint-driven fixes | `cargo clippy --fix --allow-dirty` on a clean branch |
| IDE assists | rust-analyzer "Move module to file", "Extract function", "Rename" (semantic) |
| Textual renames | `ast-grep`, `comby`, `fastmod`, `sd`; prefer AST-aware tools for Rust |
| Import updates | compiler errors plus `cargo fix`; avoid blind `sed` on `use` trees |
| Unused deps | `cargo machete`, `cargo shear`, `cargo udeps` (nightly) |
| Dead code | `cargo modules structure --orphans`, `-W dead_code`, `cargo machete` |
| Macro expansion | `cargo expand` before/after snapshots |

Rules for codemods:

- Run on a clean tree, review the diff, and run the full test suite. Codemods are refactors, not scripted edits.
- Prefer compiler-guided changes over text replacement; Rust's semantics (macros, re-exports, traits) defeat regexes.
- Commit the codemod separately from any manual fixups.

## Dependency Cleanup

- Remove unused dependencies with `cargo machete`/`cargo shear`, then verify feature sets with `cargo tree -e features`.
- Replace heavyweight or unmaintained crates deliberately; check advisory status, license, and maintenance before swapping.
- Consolidate duplicate versions (`cargo tree -d`); duplicate major versions increase binary size and type mismatches.
- For TLS, migrate to the rustls stack rather than carrying OpenSSL/native-tls (see `./04-tls-secure-transport.md`).
- Pin only what you need; avoid `=` pins except for known-broken versions and document why.

## Database and Wire Migrations

Refactors that touch persisted or wire formats need expand-contract too:

1. Expand: write both shapes; read both.
2. Backfill: migrate existing data in the background, idempotently.
3. Cut over: flip readers/writers with a flag.
4. Contract: remove the old shape after the observation window.

Never combine a schema change with an application refactor in one deploy. Keep old binaries compatible with the new schema during rollout.

## Rollback

- The old path remains until the new path has survived a full release cycle and its metrics are healthy.
- Feature flags are removed after the rollback window; a permanent flag is debt.
- Know what rollback means for persisted state: forward-compatible reads, dual writes, or a documented restore plan.
- Record the decision (ADR) with the rollback conditions so the next team understands the exit criteria.

## Worked Example: 40k-line Binary to Workspace

Baseline: one binary crate with `main.rs`, `db/`, `http/`, `domain/`, and 300+ modules. Every change rebuilds everything; two teams contend for the same files.

Steps:

1. Add integration tests covering the HTTP boundary and the main use cases.
2. Create `crates/domain` and move pure types/rules; re-export from the binary. Tests stay green.
3. Create `crates/application` with use cases and ports; move orchestration code; adapters implement ports.
4. Create `crates/adapter-postgres` and `crates/adapter-http`; move SQL and handlers; map errors at the edges.
5. Reduce `main.rs` to config loading, composition, and lifecycle.
6. Add a dependency-direction test and `cargo-deny` bans for domain imports.
7. Delete re-export shims; the binary no longer contains business logic.
8. Measure: compile time, `cargo tree` fanout, and test time before/after; publish the result.

Each step is independently mergeable and revertible. No step changes behavior.

## Refactoring Checklist

1. State the goal, boundary, and rollback plan in the PR.
2. Write or extend characterization tests before moving code.
3. Move mechanically first; change behavior in separate commits.
4. Keep the old path compiling via shims until the last caller migrates.
5. Run the full matrix (features, targets, lints) at every meaningful step.
6. Delete shims and deprecated paths on schedule.
7. Verify with the guardrails in `./07-verification-guardrails.md`.
8. Record the outcome and metrics; refactors should make future changes cheaper, and you should be able to show it.
