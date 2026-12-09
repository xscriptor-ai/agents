# Antipatterns and Case Studies

Scope: a catalog of recurring Rust structural problems, before/after case studies, decision tables for choosing a refactor, and health metrics. Use this reference to name the problem precisely and choose the smallest fix; the detailed mechanics live in the other references.

## Antipattern Catalog

| Antipattern | Symptom | Smallest fix |
|---|---|---|
| God crate | One library with hundreds of modules and dependencies; every change rebuilds everything | Extract domain/application/adapters; start with the leaf module |
| `utils`/`common` dumping ground | Unrelated helpers imported everywhere; no clear owner | Split by capability (`money`, `pagination`); move each helper to its consumer |
| Layer folders with no direction | `controllers/services/repositories` in one crate; everyone imports everyone | Add ports and dependency-direction tests; merge or extract |
| Cyclic module imports | `a::foo` uses `b::bar` and vice versa via chains | Extract the shared contract to a third module/crate; invert with a trait |
| Premature generic abstraction | Trait with one implementation and no second use case | Inline the concrete type; abstract on the third use |
| Trait soup | Dozens of one-method traits introduced "for testability" | Keep traits at I/O/composition boundaries; call concrete code directly inside the core |
| `dyn` everywhere | Boxed futures and virtual calls in hot paths; hard-to-read signatures | Default to generics/enums; use `dyn` at runtime-selected boundaries |
| Enum explosion | One enum with 60 variants mixing unrelated concerns | Split by capability; use nested enums or a registry |
| Feature soup | Mutually exclusive features, `--all-features` fails, target selection via features | Platform via `cfg`; capabilities additive; composition-root selection |
| cfg spaghetti | `#[cfg(...)]` in business logic; three nested `not` predicates | Isolate in a `sys`/platform layer; expose a target-agnostic API |
| Stringly typed | `String` status/IDs/paths everywhere; invalid states representable | Newtypes, enums, typed IDs, `PathBuf` |
| `anyhow` in a library API | Consumers cannot match errors; sources lost | `thiserror` enums per layer; `anyhow` only at binary boundaries |
| `Arc<Mutex<AppState>>` architecture | One global lock spans features; contention and poisoning | Ownership per component; channels/actors; `arc-swap` for read-mostly |
| Blocking in async | `std::fs`/CPU loops on the runtime thread; stalls | `spawn_blocking`, dedicated pool, or sync boundary |
| Hidden I/O in domain | Domain function reads env/files/network; untestable | Inject ports for clock, I/O, randomness |
| Global mutable config | `static mut`/locks around config; tests mutate ambient state | Typed config injected once; `OnceLock` for immutable boot config |
| Panic-driven control flow | `unwrap`/`expect` on input and I/O; panics across FFI | Typed results; panic only for programmer invariants |
| Path/OS assumptions | Hardcoded `/`, case-sensitive comparisons, UTF-8 paths | `Path`/`PathBuf`, platform directories, case-normalized comparisons |
| OpenSSL in every target | Cross builds and mobile packaging fight system libs | rustls with an explicit provider and trust store |
| TLS disabled for tests, shipped | `danger_accept_invalid_certs`, disabled verification behind a flag | `rcgen` test PKI; verification cannot be disabled in release builds |
| Self-signed defaults | Example server certs or generated keys used in production | Fail-closed startup with explicit certs/secret sources |
| API by struct literal | Public structs with many fields; every new field is breaking | `#[non_exhaustive]` + builder/constructor |
| Exhaustive public enums | New variant breaks downstream matches | `#[non_exhaustive]` before growth |
| Unversioned FFI | Struct layouts and vtables change in place | Versioned opaque handles, append-only vtables, ABI tests |
| Workspace-wide `--all-features` only | Never tests `--no-default-features` or target-specific dep sets | Feature powerset and per-target checks |
| Ignored deprecations | Deprecated APIs linger for years and rot | Expand-contract with a removal date and CI proof |

## Case Study 1: 40k-line Binary to Workspace

**Before:** one crate; `main.rs` owns config, DB, HTTP, and business rules; tests spin up the whole binary.

**After:** `domain` (pure), `application` (use cases + ports), `adapter-postgres`, `adapter-http`, `app-server` (composition + `main`). Integration tests target the HTTP adapter; contract tests run against DB adapters.

**What made it work:** characterization tests first, mechanical moves with re-export shims, one boundary per PR, dependency-direction test added with the split.

**Result metrics:** compile time and `cargo tree` fanout measured before/after; the domain crate builds in isolation; new adapters are added without touching use cases.

## Case Study 2: cfg Spaghetti to Platform Layer

**Before:** domain code carries `#[cfg(target_os = "linux")]`, `#[cfg(windows)]`, and `#[cfg(target_arch)]` branches for paths, clipboard, and notifications.

**After:** `platform-api` traits (`Clipboard`, `Notifier`, `Paths`), `platform-linux`, `platform-windows`, `platform-wasm` implementations; apps choose an implementation at startup. Domain code compiles unchanged for every target.

**What made it work:** classifying every `cfg` (OS vs architecture vs feature vs test), moving target-specific dependencies under `[target.'cfg(...)'.dependencies]`, and adding a target `check` matrix.

## Case Study 3: native-tls/OpenSSL to rustls

**Before:** `reqwest` with `native-tls`, a vendored OpenSSL build for musl, ad-hoc certificate handling, and `danger_accept_invalid_certs` in staging copied to production.

**After:** rustls 0.23.48+ with `aws-lc-rs`; `rustls-platform-verifier` for desktop/mobile, `webpki-roots` for containers; explicit ALPN; handshake timeouts; mTLS via a client verifier; rcgen fixtures in tests; `cargo-deny` bans `openssl`/`native-tls` outside a documented adapter.

**What made it work:** trust-store policy per surface, one provider installed at startup, migration in parallel with metrics, and deleting the verification bypasses before cutover. See `./04-tls-secure-transport.md`.

## Case Study 4: Trait Soup to Composition

**Before:** every service has a one-method trait and a mock; the composition root is 800 lines of wiring; type errors point at generic layers.

**After:** concrete domain/application code; traits only for I/O, time, randomness, secrets, and runtime-selected backends. Tests use the real core and fakes only at ports.

**What made it work:** the rule of three, deleting unused abstractions, and keeping fakes at the boundary instead of mocking internal calls.

## Case Study 5: Breaking Public API Without Breaking Users

**Before:** a published crate wants to rename a method, change an argument type, and add an enum variant in one release.

**After:** add the new method (expand), implement the old in terms of the new with `#[deprecated]`, mark the enum `#[non_exhaustive]` in the next major, publish a migration guide, remove the old method in the following major.

**What made it work:** `cargo-semver-checks` as the arbiter, doc tests for both paths, and a release-note policy that separates additions from breaks. See `./05-api-evolution.md`.

## Case Study 6: Dependency Cleanup and Compile Time

**Before:** 400 direct dependencies, duplicate majors, unused crates, and a 12-minute clean build.

**After:** `cargo machete`/`cargo shear` for unused deps, `cargo tree -d` to collapse duplicates, feature pruning, `sccache`, and a workspace split aligned to change boundaries.

**What made it work:** measuring `cargo build --timings`, changing one dependency family per PR, and keeping `cargo-deny` bans so removed crates do not creep back.

## Decision Tables

### Choose the refactor

| Problem | Refactor | Reference |
|---|---|---|
| Unclear boundaries, growing module | Workspace/crate decomposition | `./01-scalable-architecture.md` |
| New backends or teams, repeated branching | Ports and adapters, registry | `./02-growth-and-extension-points.md` |
| OS/target-specific code spreading | Platform layer + target matrix | `./03-multiplatform-targets.md` |
| TLS/trust/proxy problems, OpenSSL cross-build pain | rustls migration | `./04-tls-secure-transport.md` |
| Downstream breakage, API uncertainty | Expand-contract + semver checks | `./05-api-evolution.md` |
| Large move, fear of regressions | Characterization + strangler | `./06-incremental-refactoring.md` |
| Refactor done but no confidence | Gate matrix + benchmarks | `./07-verification-guardrails.md` |

### When not to refactor

| Situation | Do instead |
|---|---|
| No characterization coverage and no time to add it | Add the smallest boundary test first; never start blind |
| The code is scheduled for deletion or replacement | Delete or freeze it; do not polish dead code |
| The change is purely stylistic and the team disagrees | Enforce a formatter/lint and move on |
| A dependency upgrade would remove the need | Upgrade first, then reassess the structure |
| No owner and no consumer for the abstraction | Leave it concrete; revisit on the third use |

## Health Metrics

Track a small set, not a dashboard:

- Compile time for clean and incremental builds (`cargo build --timings`).
- Dependency count and duplicate majors (`cargo tree`, `cargo tree -d`).
- Feature combinations checked in CI and target coverage.
- Public API diff size per release (`cargo public-api`).
- Test suite duration and flake rate (`cargo nextest`).
- Binary size for size-sensitive targets (`cargo bloat`, WASM size).
- Number of `unsafe` blocks and their Miri coverage.
- Dependency graph acyclicity and direction-test failures (should be zero).
- Benchmark regressions on hot paths.
- Open deprecations with removal dates.

## Closing Checklist

1. Name the antipattern and the boundary it violates; do not refactor from aesthetics alone.
2. Choose the smallest refactor that removes the constraint.
3. Add tests and guardrails before or with the change.
4. Keep the old path until the new path is proven; delete it on schedule.
5. Measure the outcome and record it.
6. Update this catalog when a new recurring problem appears; the map should stay current.

## Case Study 7: Feature Unification Surprise

**Before:** a workspace where one adapter enables `tokio/full`, another enables `tokio/rt`, and a third enables `tls-ring`. The release binary carries every feature, the TLS provider is ambiguous, and a platform dependency leaks into the portable crate through feature unification.

**After:** a dependency policy section in the workspace manifest, `dep:` syntax for optional deps, a curated `--each-feature` matrix plus two realistic combinations, and a `cargo tree -e features -i tokio` review in CI. Platform selection moved to target `cfg`; TLS provider selection moved to the composition root.

**What made it work:** treating feature unification as an architectural concern, measuring the resolved graph instead of the declared one, and deleting features that existed only to select one implementation.

## Smell-to-Check Map

| Smell | Mechanical check |
|---|---|
| Domain knows about infrastructure | Dependency-direction test over `cargo metadata` |
| Unknown or misspelled `cfg` | `unexpected_cfgs` lint with declared values |
| Platform code outside the platform layer | `rg '#\[cfg\(.*target_' src` review + boundary test |
| Mutually exclusive features | `cargo hack --feature-powerset` and feature documentation |
| Accidental public API growth | `cargo public-api` diff on every PR |
| Unused dependency masking a boundary | `cargo machete`/`cargo shear` |
| Feature-only compile break | `--no-default-features` and `--each-feature` jobs |
| Deprecated API rot | `#[deprecated]` inventory with removal dates |
| Unbounded concurrency | Task/queue limits in config; load test in CI |
| Verification bypass in production | `rg 'danger|accept_invalid|verify.*false'` on release paths |
| TLS floor drift | `cargo deny` bans and a minimum-version policy |
| Divergent local/CI commands | One parity script and a pinned toolchain |

## Adoption Order for a Legacy Repository

1. Add the fast gates (fmt, clippy, check, nextest) and pin the toolchain. No structural change yet.
2. Add characterization tests at the highest-value boundary and a benchmark baseline for hot paths.
3. Add the dependency-direction test and `cargo machete`; fix only the violations that block the next step.
4. Extract the domain leaf module; prove the extraction with tests and compile-time metrics.
5. Introduce ports at I/O boundaries; migrate adapters one at a time.
6. Isolate platform code and add the target matrix.
7. Modernize TLS and the trust boundary with the rustls playbook.
8. Add semver checks before the next release; adopt expand-contract for API changes.
9. Add feature/target/Miri/loom jobs as the corresponding risk appears.
10. Revisit the map quarterly; delete checks that no longer catch anything and add ones for new failure modes.
