# Verification Guardrails for Rust Refactors

Scope: proving a restructuring did not break behavior, API, platforms, or performance, and leaving checks that prevent regression. Covers the CI gate matrix, lints, tests, feature and target matrices, semver and supply-chain checks, unsafe/concurrency verification, benchmarks, and CI hygiene.

## Gate Matrix

| Gate | Command | When |
|---|---|---|
| Formatting | `cargo fmt --all -- --check` | Every push |
| Lints | `cargo clippy --workspace --all-targets --all-features -- -D warnings` | Every push |
| Build | `cargo check --workspace --all-targets` | Every push |
| Tests | `cargo nextest run --workspace` (plus `cargo test --doc`) | Every push |
| Feature matrix | `cargo hack --feature-powerset --depth 2 check` | PR or nightly |
| Target matrix | `cargo check --workspace --target <triple>` per tier | Every push for tier 1 |
| API | `cargo semver-checks check-release` against baseline | PRs to release branches |
| Supply chain | `cargo deny check` (advisories, bans, licenses, sources) | Every push |
| Unsafe | `cargo +nightly miri test` on unsafe-heavy crates | PR or nightly |
| Concurrency | `loom` model tests | PR for changed concurrency |
| Benchmarks | `cargo bench` against saved baseline | PRs touching hot paths |
| Docs | `cargo doc --no-deps` with `-D warnings` | Every push |

Keep the fast gates on every push and the expensive ones on a schedule or path filter. A gate that takes 40 minutes and runs on every commit gets disabled.

## Lints

- Prefer workspace lints over per-crate drift:

```toml
[workspace.lints.rust]
unsafe_code = "forbid"          # or "warn" with a documented exception
unused_must_use = "deny"
missing_debug_implementations = "warn"

[workspace.lints.clippy]
dbg_macro = "deny"
todo = "deny"
unwrap_used = "warn"            # tune per crate; libraries often deny
expect_used = "warn"
undocumented_unsafe_blocks = "deny"
```

- `clippy::pedantic` is not a goal by itself. Enable specific lints that catch real defects in your domain; document exceptions.
- `-D warnings` in CI prevents warning debt, but pin the toolchain so a new lint does not break the build unexpectedly. Update the toolchain in a dedicated PR.
- Use `#[expect(lint, reason = "...")]` instead of `#[allow]` when the exception is intentional; it fails when the lint stops firing.
- `unsafe_code = "forbid"` at workspace level is a strong default for application crates; opt in per crate where needed.

## Tests That Matter After a Refactor

- Unit tests stay beside code; they should not depend on module paths or private APIs that moved, or they will need mechanical updates for the wrong reason.
- Integration tests exercise public crates through their real API; these are the refactor contract.
- Contract tests for every port and adapter pair: one suite, many implementations.
- Snapshot tests (`insta`) for serialized output and error formatting; review snapshot diffs in review, not blindly accept them.
- Property tests for invariants (round-trip, idempotence, ordering); they catch structural regressions that examples miss.
- Compile-fail tests (`trybuild`) for macro APIs and type-state; restructure macros only with the snapshots updated deliberately.
- Doc tests are part of the public contract; keep examples compiling and meaningful.

Nextest guidance:

- `cargo nextest run --workspace --all-features` for fast, parallel test execution with per-test isolation.
- Use profiles for slow/network tests; do not hide flaky tests behind `#[ignore]` without an issue and owner.
- Retries mask nondeterminism; fix the race or quarantine with a tracking issue.

## Feature Matrix

- `cargo hack --feature-powerset --depth 2 check` catches combinations that do not compile; depth 2 is usually enough without exponential blowup.
- For crates with many independent features, use `--each-feature` plus a curated set of important combinations.
- Test `--no-default-features` explicitly for libraries; it is a supported configuration until you document otherwise.
- Test `--all-features` separately; a powerset can miss interactions that all-features reveals, and vice versa.
- Document the supported combinations in the README and make unsupported combinations explicit (compile errors or `compile_error!`).

## Target Matrix

- Tier 1: full `check` + tests where the host allows (Linux, macOS, Windows runners).
- Tier 2: `cargo check --target` and a smoke test under QEMU/emulator; `cross` for Linux foreign architectures.
- WASM: `cargo check --target wasm32-unknown-unknown`, `wasm-pack test --headless` for browser-facing crates, size budget with `wasm-opt`/`twiggy`.
- Mobile: `cargo ndk -t arm64-v8a -t armeabi-v7a build` and XCFramework builds for iOS; at minimum compile the bindings crate per target.
- MSRV: `cargo +<msrv> check --workspace --all-features`; use `cargo msrv verify` to keep `rust-version` honest.
- Cross-compiled code is untested by default; a target job that only checks types is a weak guarantee. Add at least a startup smoke test for promised targets.

## API and Semver

- `cargo semver-checks check-release` against the last published version on every release-bound PR.
- `cargo public-api` diff for reviewers when the interface changes; commit the diff or link it in the PR.
- Verify feature-gated APIs are additive: removing or changing an item behind a feature is still a breaking change for users of that feature.
- Check auto-trait changes (`Send`, `Sync`, `Unpin`) with a compile test; adding `Rc` inside a public type can silently make it `!Send`.
- Keep a migration guide for every major release and a deprecation window for removals.

## Supply Chain

- `cargo deny check advisories bans licenses sources` in CI with a reviewed `deny.toml`.
- Use `cargo audit` in addition if your organization already standardizes on it; do not maintain two unrelated policies.
- `cargo vet`/`cargo crev` for reviewed dependency audits in high-assurance projects; budget the maintenance.
- Generate an SBOM for releases (`cargo cyclonedx`, `cargo sbom`) and keep build metadata (`--locked`, pinned toolchain).
- Verify crate contents before publish: `cargo package --list`, no fixtures/secrets, correct license files.
- Version floors are policy: require patched TLS/crypto versions (see `./04-tls-secure-transport.md`) and enforce them with `cargo-deny` bans or `[patch]`/`cargo update --precise`.

## Unsafe and Concurrency Verification

- Every `unsafe` block: a `// SAFETY:` comment stating the invariant, a safe wrapper, and tests. `undocumented_unsafe_blocks` makes this mechanical.
- Miri for UB detection: `cargo +nightly miri test` on the crates that use unsafe; keep the suite small enough to run often.
- Sanitizers for FFI and data races: `-Zsanitizer=address` and `-Zsanitizer=thread` on nightly, on targeted test binaries.
- Loom for lock-free and concurrency primitives: model the interleavings, not production code paths; keep model tests deterministic and fast.
- Race-prone async: review cancellation safety at every `select!` and `timeout`; add tests that cancel at each await point where feasible.
- FFI: fuzz the boundary and test with the C-side harness; assert no panics cross `extern "C"`.

## Performance Guards

- Baseline before refactor: `criterion` or `divan` benchmarks with saved results; `iai-callgrind` for instruction/cycle stability in CI.
- Guard thresholds, not exact numbers: a 5-10% regression on a hot benchmark fails the PR; noise is documented.
- Profile in release-like builds (`--release`, `debug = 1` for symbols); debug-build profiles mislead.
- Track binary size (`cargo bloat`) and compile time (`cargo build --timings`) when restructuring crates; extraction should improve or at least not regress them.
- Add `#[inline]`/generics only with measurements; structural refactors often change inlining behavior invisibly.

## CI Hygiene

- Pin the toolchain (`rust-toolchain.toml`) and use the same version locally and in CI; update deliberately.
- Use `--locked` for builds and `cargo fetch --locked` for reproducibility.
- Cache Cargo registry, git, and target directories; use `sccache` for large workspaces.
- Run the same commands locally that CI runs; store them in a `justfile`, `Makefile`, or `xtask` so they cannot drift.
- Required checks and merge queues prevent "green on my branch" merges; keep PR branches rebased or use merge queues.
- Keep CI logs small: `--quiet` where noisy, upload artifacts for failures, and avoid dumping secrets or environment in logs.

## Refactor-Specific Verification Checklist

1. Characterization snapshots are unchanged unless the behavior change is intentional and reviewed.
2. Public API diff is empty for non-breaking PRs; breaking changes carry a major version and migration notes.
3. Dependency graph is acyclic and direction tests pass.
4. Feature powerset and target matrix are green.
5. TLS/config/handshake tests pass on every promised platform; no verification bypasses in release builds.
6. Unsafe changes have SAFETY comments and Miri coverage; concurrency changes have loom coverage.
7. Benchmarks show no unexplained regression; compile time and binary size are recorded.
8. Supply-chain checks pass; no new advisories, unmaintained crates, or license surprises.
9. Docs and examples compile; the deprecation timeline is documented.
10. The old path is deleted and the new guardrails are in place.

## Failure Triage Playbook

When a refactor PR goes red, classify before fixing:

| Symptom | Likely cause | First action |
|---|---|---|
| Compile errors only in one crate | Visibility or re-export shim missing | Fix the boundary, do not widen `pub` |
| Trait bound errors at call sites | Generic parameter or `impl Trait` changed | Prefer a new method or a compatibility shim over rewriting callers |
| Feature powerset failure | A feature combination lost a dependency or `cfg` | Move the dependency to the correct feature/target section |
| Target-only failure | Platform dependency leaked into portable code | Move the code into the platform layer; re-run the target check |
| Snapshot diffs | Intentional behavior change mixed into a move | Split the PR: revert the behavior change, land the move, re-apply |
| Flaky test after concurrency change | Ordering or cancellation assumption | Reproduce with loom or a stress test; fix the invariant, not the test |
| Benchmark regression | Lost inlining, extra allocation, changed dispatch | Inspect codegen and hot path; add a regression budget before optimizing |
| Semver check failure | Unintended API surface change | Confirm the version bump or restore the signature; never silence the check |
| Advisory failure | A dependency floor moved | Update to the patched release; document any exception with an expiry |

Rules:

- Never "fix" a red gate by weakening it in the same PR that needs it. Change the policy in a separate, reviewed commit.
- Reproduce failures with the exact CI command and toolchain; local drift (stable vs nightly, feature flags) is the usual suspect.
- Keep a quarantine list for known flaky tests with an owner and a date; a permanently ignored test is a missing gate.

## Local Parity Script

Keep one command that runs the fast gates exactly as CI does:

```bash
#!/usr/bin/env bash
set -euo pipefail
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo nextest run --workspace
cargo test --workspace --doc
cargo deny check advisories bans licenses sources
```

Run it before pushing; if it needs different flags than CI, fix the script rather than remembering the difference. Add the slow gates (powerset, target matrix, Miri, benchmarks) to a `just check-all` or `xtask check-all` target so contributors can opt in early.
