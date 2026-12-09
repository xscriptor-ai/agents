# Public API Evolution and Semver-Safe Refactoring

Scope: changing the surface of a shared or published Rust crate without breaking consumers. Covers Rust-specific semver hazards, public-API tooling, `#[non_exhaustive]`, sealed traits, builders and type-state, error surfaces, feature-gated APIs, MSRV policy, and expand-contract migration.

## Why Rust Semver Is Subtle

Cargo's semver compatibility rules are not just "signature changes". These can all break downstream code:

- Adding an enum variant breaks exhaustive `match` in consumers.
- Adding a public struct field breaks struct literal construction and exhaustive destructuring.
- Adding a trait method breaks external implementors unless the method has a default.
- Adding a required generic parameter, lifetime, or trait bound breaks call sites.
- Changing a function from generic to concrete (or vice versa) can break inference and turbofish.
- Adding an inherent method can create method-resolution ambiguity in rare cases.
- Making a type `#[non_exhaustive]` is breaking for code that constructed or matched it exhaustively before.
- Changing error types, `Display` strings that are documented, or auto-trait implementations (`Send`, `Sync`, `Unpin`) can break consumers.
- Raising the MSRV is a compatibility break for some consumers; treat it as at least a minor with an explicit policy.

Use `cargo-semver-checks` as the arbiter, not intuition.

## Public API Tooling

| Tool | Role |
|---|---|
| `cargo-semver-checks` | Compares the current crate against a baseline (published version, git ref) and flags breaking changes |
| `cargo public-api` | Renders the public API as text/JSON; diff it in review |
| `cargo doc --no-deps` | Finds broken intra-doc links and undocumented items |
| `cargo test --doc` | Executes examples that are part of the contract |
| `cargo deny check` | Licenses, advisories, bans, sources |
| `cargo msrv` | Finds and verifies the minimum supported Rust version |

CI pattern:

```bash
# PR job: compare against the latest published release
cargo semver-checks check-release

# Optional: diff the rendered API for reviewers
cargo public-api --simplified > api.txt
```

Pin the baseline explicitly (`--baseline-rev`, `--baseline-version`) so PR comparisons are deterministic. Run the full check on release branches, not only on PRs.

## Designing for Growth Before You Need It

- Mark public enums that may gain variants `#[non_exhaustive]`. This forces downstream wildcard arms and makes variant additions non-breaking.
- Mark public structs that may gain fields `#[non_exhaustive]` when you want to keep the ability to add fields. Downstream then uses a constructor/builder, not struct literals.
- Seal traits that are not meant for downstream implementation:

```rust
mod private { pub trait Sealed {} }
pub trait Codec: private::Sealed {
    fn encode(&self, out: &mut Vec<u8>);
}
impl private::Sealed for Json {}
impl Codec for Json { /* ... */ }
```

- Provide constructors and accessors instead of public fields for types with invariants.
- Prefer `impl Trait` in argument position (`impl AsRef<Path>`) to reduce monomorphization friction in signatures; be aware it is still a generic parameter for type inference.
- In return position, `impl Trait` hides the concrete type but freezes the visible capability set; adding trait implementations later is non-breaking, changing the hidden type may be breaking if consumers rely on auto traits. Document what is guaranteed.
- Use `#[must_use]`, `#[doc(alias = "...")]`, and `#[deprecated(since = "x.y.z", note = "use ...")]` as first-class API tools.

## Breaking-Change Catalog and Safe Alternatives

| Intended change | Safe approach |
|---|---|
| Add enum variant | `#[non_exhaustive]` beforehand; otherwise major |
| Add struct field | `#[non_exhaustive]` + builder/constructor; otherwise major |
| Add trait method | Default implementation, or seal the trait |
| Rename method/type | Keep the old name as a deprecated forwarding shim for one major cycle |
| Change argument type | Add an overload-style new method; deprecate the old one |
| Change return type | Add a new method; do not change in place |
| Change error variants | `#[non_exhaustive]` error enum or opaque error alias; map internally |
| Remove a feature | Deprecate the feature and document a migration; removal is major |
| Raise MSRV | Minor with policy and CI proof; major if the crate promises old toolchains |
| Change `Display` | Treat as breaking when documented or parsed by consumers |

## Builders and Type-State

- Builders are the growth-friendly way to construct structs with many optional fields. Prefer a hand-written builder or a maintained derive (`bon`, `typed-builder`) over a bespoke pattern with subtle defaults.
- Keep builders additive: adding a setter is non-breaking; adding a required parameter to `build()` is breaking.
- Use type-state when invalid combinations are a real hazard (protocol, auth, lifecycle). Do not use it for optional configuration; it inflates types and error messages.
- Validate in `build()` and return a typed error; document that construction can fail. Avoid panicking constructors on user input.
- `Default` is a compatibility commitment: changing defaults changes behavior. Document and test defaults.

## Error Surfaces

- Public error enums should be `#[non_exhaustive]` (or opaque newtypes) unless you commit to a closed set.
- Preserve `source()` chains; consumers rely on them for diagnostics. Use `#[source]`/`#[from]` deliberately.
- Do not expose `anyhow::Error` in a public library API; it erases the error contract. Convert to a typed error at the boundary.
- Document which errors are retryable and whether retries are safe.
- Keep `Display` messages stable when they are part of user-facing docs; add structured fields for programmatic access.
- `std::error::Error::source` returning `None` where a cause exists is a bug that hides diagnostics.

## Features and Conditional APIs

- Features are additive; enabling a feature must not remove or change existing API in a breaking way.
- Gate optional functionality behind features, but keep the core types independent of optional backends.
- Document the supported feature combinations and test them with `cargo-hack`.
- `default = []` is a compatibility decision: adding a default feature can change behavior and dependency graphs for everyone. Prefer opt-in for new heavy capabilities.
- Optional dependencies via `dep:` avoid leaking implicit features and keep the namespace clean.

## MSRV Policy

- Declare `rust-version` in `Cargo.toml` and inherit it in workspaces. Cargo's MSRV-aware resolver (1.84+) and `resolver = "3"` help avoid dependency floors that silently raise your MSRV.
- Test the MSRV in CI with `cargo +<version> check --workspace --all-features` (or `cargo msrv verify`).
- Raising MSRV is at least a minor release for libraries; state the policy in the README (for example, "MSRV increases are minor releases; the last two stable releases are supported").
- Do not raise MSRV just to use a new convenience API in a library; measure the consumer cost.

## Expand-Contract for API Migrations

The only safe way to rename or reshape a public API across a major version:

1. **Expand**: add the new API alongside the old one; implement one in terms of the other.
2. **Deprecate**: mark the old API `#[deprecated(since = "…", note = "use …")]`; keep it working for the deprecation window.
3. **Migrate**: update documentation, examples, and first-party consumers; publish a migration guide.
4. **Contract**: remove the old API in the next major release; verify with `cargo-semver-checks` that the removal is classified correctly.

Rules:

- Never remove and add in the same minor release.
- Keep shims thin; they are compatibility code and should be deleted on schedule.
- Test the old path until removal so deprecation does not mean bit rot.
- Announce timelines in the CHANGELOG and release notes; do not surprise downstream.

## Release Discipline

- Run `cargo semver-checks` and `cargo test --doc` before tagging.
- Build with `--locked` and publish from a clean checkout in CI, never from a dirty tree.
- Keep a CHANGELOG with Added/Changed/Deprecated/Removed/Fixed/Security sections; link each entry to the PR.
- Use `cargo-release`/`release-plz` or an equivalent reviewed flow; avoid hand-editing versions across a workspace.
- Verify the published crate contents (`cargo package --list`) so examples, fixtures, and secrets do not ship.
- Consider a release checklist that includes MSRV, feature matrix, docs, and semver checks; automation reduces drift.

## API Refactor Checklist

1. Render the current public API and decide what is contract versus implementation detail.
2. Add `#[non_exhaustive]`/sealing where growth is expected; do it in a major release if it changes downstream exhaustiveness.
3. Introduce builders or constructors instead of public fields before you need to add fields.
4. Make the error surface typed, documented, and non-exhaustive.
5. Add `cargo-semver-checks` to CI with an explicit baseline.
6. Migrate via expand-contract; deprecate before removing.
7. Test doc examples as part of CI; they are contract tests.
8. State the MSRV policy and verify it mechanically.
9. Publish release notes that separate breaking changes from additions.
10. After the major release, delete shims and update the migration guide with real-world notes.

## Trait and Generic Signature Evolution

Trait method additions and generic-bound changes are the most common source of "it compiled before" regressions in Rust libraries.

| Change | Downstream impact | Safe approach |
|---|---|---|
| Add required trait method | Breaks every external implementor | Add a defaulted method; document the default semantics |
| Add generic parameter to a public type | Breaks downstream type annotations and impls | Introduce a new type or a type alias with a default parameter |
| Add a trait bound to `impl` | Breaks callers whose types no longer satisfy the bound | Add a specialized impl or a new method instead |
| Change `impl Trait` return to a named type | Usually non-breaking, but locks in future changes | Prefer `impl Trait` when the concrete type is an implementation detail |
| Change a named return type to `impl Trait` | Loses downstream nameability and can break trait bounds | Only in a major release, with a migration note |
| Add `auto trait` requirement (e.g. `Send`) | Breaks downstream usage across threads | Treat as breaking; document the reason and the workaround |
| Remove `auto trait` impl | Breaks consumers that relied on `Send`/`Sync`/`Unpin` | Major; add a compile-time assertion test to catch it |
| Change `where` clause ordering or inlining | Usually non-breaking, but affects inference | Keep signatures semantically identical; use `cargo-semver-checks` |

- Prefer adding a new method over changing an existing signature; forward the old method to the new one behind `#[deprecated]`.
- For generic types, adding a parameter with a default (`struct Client<T = Noop>`) is often source-compatible but still affects type inference and pattern matching; verify with `cargo-semver-checks` and examples.
- Test trait changes with a downstream fixture crate that implements the trait, not only with in-crate implementations.
- Document the object-safety contract: if `dyn Trait` is supported, adding generic methods or `async fn` can break it even with a default body.

## Auto Traits and Compile-Time Contracts

- `Send`, `Sync`, and `Unpin` are part of a public type's contract in async and multithreaded code. Adding an `Rc`, `Cell`, or `*mut T` inside a public struct can silently remove `Send`/`Sync`.
- Add static assertions to lock the contract:

```rust
fn _assert_send_sync<T: Send + Sync>() {}
fn _assert_client() { _assert_send_sync::<Client>(); }
```

- Futures returned by public `async fn` traits carry hidden auto-trait requirements. If downstream consumers spawned them on a multithreaded runtime before, a change that makes the future `!Send` is breaking even though the signature looks unchanged.
- Document whether a type is `repr(C)` or has layout guarantees; otherwise treat layout as unspecified and changeable.
