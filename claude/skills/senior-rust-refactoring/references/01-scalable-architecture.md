# Scalable Rust Architecture: Crates, Modules, Boundaries, Visibility

Scope: how to lay out a growing Rust repository so that team size, feature count, and target count can increase without turning the dependency graph into a knot. Covers workspace and crate taxonomy, module trees, visibility, dependency direction, facade crates, cyclic-dependency recovery, test placement, and mechanical enforcement.

## Mental Model

- Architecture in Rust is mostly encoded in three places: the workspace graph (crates), the module tree (`mod`/`pub`), and the type signatures at boundaries. Files are an implementation detail.
- Public means forever. Every `pub` item is a semver commitment unless the crate is private. Default to private (`pub(crate)`), widen only when a consumer exists.
- A boundary is real only if it owns data and can change independently. A folder named `domain` that imports `sqlx` is decoration, not a boundary.
- Compile time is a design signal. A change that forces a rebuild of the entire workspace usually means a boundary is drawn in the wrong place.
- The workspace is a graph, not a tree. Cycles at the crate level are impossible (Cargo rejects them), so cycles appear as merged crates or `dev-dependencies` hacks. At the module level cycles are legal but always a design smell.

## Baseline Layout (2026)

A layout that scales from one binary to a product family:

```text
repo/
  Cargo.toml                # [workspace] members, resolver = "3", workspace lints/deps
  rust-toolchain.toml       # pinned channel + components
  crates/
    domain/                 # pure business types and rules; no I/O, no async runtime
    application/            # use cases; depends on domain; defines ports
    adapters/
      http/                 # inbound adapter
      postgres/             # outbound adapter
      platform-unix/        # OS-specific implementation
      platform-windows/
    platform-api/           # small traits/types shared by platform adapters
    telemetry/              # tracing/metrics wiring
  apps/
    server/                 # thin binary: reads config, composes adapters, runs
    cli/
  xtask/                    # repo automation (optional)
  tests/                    # workspace-level integration tests (optional)
```

This is one valid shape, not a mandate. Vertical-slice layouts (`features/orders/{domain,api,store}`) scale equally well when change frequency follows business capabilities. The invariant is dependency direction, not folder names.

## Crate Taxonomy

| Kind | Examples | Rules |
|---|---|---|
| Domain/leaf | `domain`, `money`, `ids` | No I/O, no framework types, no `tokio`, no `sqlx`, minimal deps |
| Application | `application` | Orchestrates domain; declares ports; depends on domain only |
| Adapter | `adapter-postgres`, `adapter-http` | Implements ports; owns external types; maps errors at the boundary |
| Platform | `platform-api`, `platform-unix` | Target-specific code isolated; domain stays portable |
| Composition | `app-server`, `app-cli` | Wires everything; may depend on all; contains `main` |
| Tooling | `xtask` | Build/release automation; never a dependency of product crates |

Rules of thumb:

- A crate should have one reason to change and one owner. If two teams must coordinate every release, split or merge until ownership is clear.
- Do not create a crate per module. Crates add semver, feature-unification, and compile-fanout costs. Extract when reuse, ownership, compile time, or a hard API contract justifies it.
- `commons`, `utils`, and `shared` crates become dumping grounds. Prefer narrow names (`money`, `pagination`, `telemetry`) that describe capabilities.
- Keep the shared kernel tiny: identifiers, time, money, pagination, result types. Everything else belongs to a domain.

## Dependency Direction

Canonical direction for a layered design:

```text
apps -> adapters -> application -> domain
apps -> platform adapters -> platform-api
everything -> telemetry?  (prefer explicit injection over a global dep)
```

Rules:

1. Domain crates depend on nothing internal and on very little externally.
2. Application crates depend on domain; they define traits (ports) that adapters implement.
3. Adapters depend on application/domain types; they may use external crates freely.
4. `main` is the only place that knows concrete adapters and lifecycle order.
5. Tooling, test fixtures, and examples may be `dev-dependencies` and can point "upward"; product code cannot.

Recovering from a cycle:

- If `a` and `b` depend on each other, either merge them (they are one boundary) or move the shared contract into a third crate that both depend on.
- Extract the *consumer-owned* trait into the consumer crate and implement it for the provider type in the consumer's adapter crate. Rust's orphan rules permit this only when at least one side is local, which is usually the case inside one workspace.
- Use generic parameters or trait objects to invert at the call site instead of importing the concrete type.

## Modules, Visibility, and Facades

- `pub(crate)` is the default for items that must cross modules inside a crate. `pub(super)` for parent-only helpers. `pub` only for the public API.
- Re-export deliberately: keep implementation modules private and expose a curated facade.

```rust
// lib.rs
mod error;
mod model;
mod store;

pub use error::{StoreError, StoreResult};
pub use model::{Account, AccountId};
pub use store::{AccountStore, PostgresStore};
```

- Private modules prevent deep imports; consumers cannot reach `crate::model::account::inner`.
- `#[doc(hidden)]` is not a stability tool. If it is `pub`, it is callable and must be treated as API.
- Prefer a crate-level facade over re-exporting half the ecosystem in a `prelude`. `prelude` modules are viral and freeze names forever.
- Newtypes around foreign types enforce invariants and insulate the domain from dependency version churn (`AccountId(Uuid)` rather than raw `Uuid`).
- Keep `impl` blocks near the type or near the trait they implement, not in random modules; Rust allows scattering impls, reviewers cannot follow them.

## Workspace Mechanics

```toml
[workspace]
members = ["crates/*", "apps/*"]
resolver = "3"

[workspace.package]
edition = "2024"
rust-version = "1.85"
license = "MIT OR Apache-2.0"

[workspace.dependencies]
serde = { version = "1", features = ["derive"] }
tokio = { version = "1", features = ["rt-multi-thread", "macros"] }
domain = { path = "crates/domain" }

[workspace.lints.rust]
unsafe_code = "forbid"

[workspace.lints.clippy]
dbg_macro = "deny"
todo = "deny"
```

- Inherit with `serde.workspace = true` and `domain = { workspace = true }`; do not copy versions per crate.
- Workspace lints apply only if each crate opts in with `[lints] workspace = true`.
- `resolver = "3"` is the edition-2024 default and is MSRV-aware when `rust-version` is set.
- Avoid wildcard path dependencies across unrelated products; one workspace per product family is usually better than one giant workspace for the whole company.

## Where Tests Live

| Test type | Location | Purpose |
|---|---|---|
| Unit | `#[cfg(test)] mod tests` beside code | Private behavior, fast |
| Integration | `crates/<crate>/tests/` | Public API of one crate |
| Contract | `crates/<port>/tests/` or shared fixtures | Every adapter satisfies the same port semantics |
| Workspace end-to-end | `tests/` or `apps/<app>/tests/` | Real composition, fewer of these |
| Compile-fail | `trybuild` in the crate that owns the macro/type-state API | Diagnostics and compile-time invariants |
| Cross-target | CI jobs per target, not separate test crates | Platform behavior |

Port contract tests are the highest-leverage pattern in a modular Rust repo: write one generic suite and run it against every adapter implementation.

## Enforcement (Make It Mechanical)

| Check | Tool | What it catches |
|---|---|---|
| Acyclic crate graph | `cargo metadata` graph test or `cargo-modules structure --acyclic` | Accidental cycles/merges |
| Forbidden dependency edges | `cargo-deny` bans, custom `cargo metadata` test | Domain importing an adapter |
| Unused dependencies | `cargo-machete`, `cargo-shear`, `cargo-udeps` | Ghost deps that mask boundaries |
| Visibility drift | `cargo public-api`, review | Accidental `pub` surface growth |
| Feature pressure | `cargo-hack --feature-powerset` | Combinations that do not compile |
| Architecture drift | `cargo modules structure --orphans`, dead-code warnings | Dangling modules and abandoned code |

Example dependency-direction test (no extra tools):

```rust
#[test]
fn domain_has_no_infrastructure_dependencies() {
    let metadata = cargo_metadata::MetadataCommand::new().exec().unwrap();
    let domain = metadata.packages.iter().find(|p| p.name == "domain").unwrap();
    for dep in &domain.dependencies {
        let name = dep.name.as_str();
        assert!(
            !matches!(name, "sqlx" | "axum" | "tokio" | "adapter-postgres"),
            "domain must not depend on {name}"
        );
    }
}
```

A stricter version walks `metadata.resolve.nodes` and asserts the full reachable set of `domain`. Prefer a small allowlist over a blocklist when the domain crate is young.

## Anti-Patterns

- **Layer cake with no rule**: `controllers/services/repositories` folders in one crate, where the service imports the ORM directly and every "layer" imports every other. Folders do not enforce direction; types and tests do.
- **God crate**: one library with 200 modules and 400 dependencies. Split by capability, not by file type.
- **Premature microcrates**: `types`, `traits`, `errors`, `constants` crates that only exist to be imported everywhere. They add friction and feature-unification cost without boundaries.
- **Facade leaks**: re-exporting `sqlx::Error` or `reqwest::Error` from the domain. Map external errors to domain errors at the adapter edge.
- **Feature-gated architecture**: using Cargo features to select layers/backends at compile time across the whole graph. Use traits and composition; reserve features for additive capabilities.
- **`pub(crate)` sprawl**: making everything crate-visible to avoid designing a facade. Widen visibility per module, not globally.

## Refactor Checklist

1. Map the current graph: `cargo metadata --format-version 1`, `cargo tree -d`, `cargo modules structure`.
2. Name the boundary you are creating and the dependency edge it removes. Write it in the PR description.
3. Add characterization tests at the edge you are about to move (see `./06-incremental-refactoring.md`).
4. Move code mechanically first (`git mv` + `pub use` shims), then change behavior in a separate commit.
5. Introduce the port trait in the consumer crate; implement it in the adapter; keep the old call path behind a facade until call sites migrate.
6. Add the enforcement check in the same PR that creates the rule; do not rely on review.
7. Delete shims and deprecated paths once the graph and tests are green.
8. Record the decision (ADR or module doc) and the enforcement location so the next change does not reopen it.
