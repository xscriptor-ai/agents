---
name: senior-rust-refactoring
description: 'Rust refactoring and scalable architecture pack, current for 2026 (edition
  2024, Rust 1.100.x, rustls 0.23.48): workspace and crate decomposition, module and
  visibility boundaries, dependency direction, ports-and-adapters growth, extension
  points and plugin registries, config and error taxonomy, multiplatform cfg/feature
  strategy (Linux, macOS, Windows, WASM/WASI, Android, iOS), the current rustls TLS
  stack (aws-lc-rs provider, X25519MLKEM768 post-quantum default, rustls-platform-verifier
  0.7, mTLS, ALPN, QUIC, certificate rotation, secrets), semver-safe public API evolution,
  incremental strangler and extraction playbooks, and verification guardrails (nextest,
  cargo-hack feature powerset, cargo-semver-checks, Miri, loom, benchmarks). Use when
  reorganizing a growing Rust codebase, splitting a binary into crates, fixing cyclic
  or inverted dependencies, adding platform abstraction layers, modernizing TLS, making
  public APIs evolvable, or planning and verifying a large refactor without regressions.'
---

# Rust Refactoring

Engineering discipline for reshaping a Rust codebase that is growing: where code lives, which way dependencies point, how platforms and transports are abstracted, and how changes land without breaking downstream users or behavior. This pack is the map; depth lives in `references/`, one topic per file. It complements the `rust` language pack (language/API mechanics) and the `architecture` practice pack (system-level and distributed decisions); this pack is specifically about restructuring Rust code in place.

## Baseline (2026)

- Editions 2021 and 2024 are supported; edition 2024 is the default for new crates. Rust 1.100.x is the current stable line. Pin the toolchain in `rust-toolchain.toml` and declare `rust-version`; verify upstream before quoting a floor.
- Cargo workspace inheritance, workspace lints, `resolver = "3"`, and MSRV-aware dependency resolution are the baseline for multi-crate repositories.
- TLS baseline for new code is the rustls 0.23 line (0.23.48 at time of writing): `aws-lc-rs` is the default provider, the `ring` provider is deprecated, `X25519MLKEM768` is preferred first, and P-384 now outranks classical X25519/P-256. Pair with `tokio-rustls` 0.26.x, `hyper-rustls` 0.27.x, and `rustls-platform-verifier` 0.7.x. See `./references/04-tls-secure-transport.md`.
- Versions move: every crate version in this pack is a floor or "verify upstream", never a promise. Prefer ranges and lockfiles over copied numbers.

## Non-Negotiable Core Rules

1. Green baseline before restructuring. Characterization tests, snapshots, and benchmarks exist first; a refactor that changes behavior and structure in the same step is unreviewable. See `./references/06-incremental-refactoring.md`.
2. Boundaries are expressed in the type system and enforced in CI, not in reviewer memory: `pub(crate)` by default, narrow re-exports, and dependency-direction tests over `cargo metadata`. See `./references/01-scalable-architecture.md`.
3. Dependencies point toward stability: domain logic never imports infrastructure, transport, or platform crates. Adapters depend on ports; binaries compose everything. See `./references/01-scalable-architecture.md` and `./references/02-growth-and-extension-points.md`.
4. No abstraction before the second real use case, and no platform `cfg` in domain logic. Isolate OS, target, and transport differences behind a small abstraction crate. See `./references/03-multiplatform-targets.md`.
5. Cargo features are additive; platform selection uses target `cfg`, not mutually exclusive features. Every feature combination that ships is checked in CI. See `./references/03-multiplatform-targets.md` and `./references/07-verification-guardrails.md`.
6. Public API changes are semver decisions. Add, deprecate, then remove across releases; use `#[non_exhaustive]`, sealed traits, and expand-contract shims deliberately. See `./references/05-api-evolution.md`.
7. TLS is not hand-rolled and not platform-implicit: use the rustls stack with an explicit crypto provider, a deliberate trust-store policy, ALPN set, timeouts around handshakes, and no secret-bearing `Debug` or key logging in production. See `./references/04-tls-secure-transport.md`.
8. Every refactor is incremental and reversible: small commits, mechanical moves separated from behavioral changes, feature flags or facades for cutovers, and a rollback path until the new path is proven. See `./references/06-incremental-refactoring.md`.
9. Verification is a gate, not an afterthought: fmt, clippy with `-D warnings`, nextest, feature powerset, target matrix, semver checks, advisories, and benchmark guards. See `./references/07-verification-guardrails.md`.
10. Unsafe and concurrency refactors carry proof obligations: Miri/loom coverage, documented `// SAFETY:` invariants, and no held guards or blocking work across `.await`. See `./references/07-verification-guardrails.md`.
11. Secrets stay out of logs, error chains, `Debug`, and repository history; key material is typed, zeroized where feasible, and loaded from secret stores or files with restrictive permissions. See `./references/04-tls-secure-transport.md`.
12. Measure structural change: compile time, dependency count, feature combinations, binary size, public API diff, and target coverage are tracked before and after. See `./references/08-antipatterns-and-case-studies.md`.
13. The refactor is done when the old path is deleted, the documentation and CI matrix reflect the new structure, and the guardrails that prevent regression are in place.
14. When this pack and the installed toolchain or crate differ, the installed version wins: verify upstream and prefer the pinned configuration in the repository.

## Decision Tables

### When to split a module or crate

| Signal | Action |
|---|---|
| File or module mixes transport, persistence, and business rules | Split by capability and dependency direction, not by file type |
| Two applications reuse a subset of the code | Extract a library crate with an explicit public API |
| Compile time or feature unification is dominated by one area | Extract a focused crate; verify with `cargo build --timings` |
| Ownership or release cadence differs | Separate crate with its own version and owners |
| Only one binary consumes it and no contract exists yet | Keep it a module; extract later with a facade |

### Ports, generics, or dynamic dispatch

| Need | Choose |
|---|---|
| Hot path, one implementation per binary, monomorphization acceptable | Generic parameter or `impl Trait` |
| Runtime-selected implementation, plugin registry, test double at the edge | `dyn Trait` behind `Arc`/`Box` |
| Closed set that must be exhaustively matched | `enum` with exhaustive `match` |
| Open set that downstream code may extend | Trait with documented contract; seal only if closed |
| Cross-crate boundary with semver commitments | Small trait, object-safe, documented in the public API |

### Multiplatform abstraction

| Situation | Pattern |
|---|---|
| A few OS calls in otherwise portable code | Small `#[cfg]` helper inside one `sys` module |
| Several OSes with genuinely different APIs | `platform` trait(s) + per-OS implementation crates |
| Web + native targets | Core crate is `no_std`-friendly; host adapters per target |
| Mobile embedding | Stable C ABI or `uniffi`-generated bindings at the edge |
| WASM in the browser | Keep core pure; do I/O, time, and TLS in the host (browser) |

### TLS trust and provider

| Context | Default |
|---|---|
| Client app on desktop/mobile with OS trust store | rustls + `rustls-platform-verifier` + `aws-lc-rs` provider |
| Containerized service with static roots | rustls + `webpki-roots` + `aws-lc-rs` provider |
| Service-to-service with a private CA | rustls + private roots + client-certificate verifier (mTLS) |
| FIPS-required environment | `aws-lc-rs` FIPS feature/provider; verify certification scope upstream |
| Legacy peer that only supports OpenSSL quirks | Isolate `native-tls`/OpenSSL behind an adapter; do not spread it |

### Public API change

| Change | Semver and mechanism |
|---|---|
| Add an enum variant or struct field downstream may match/construct | Usually major; use `#[non_exhaustive]` before you need growth |
| Add a trait method | Major for external implementors; provide a defaulted method or seal the trait |
| Add a new API | Minor; deprecate the old path in the same release |
| Change behavior without signature change | Treat as major if observable; document and test |
| Raise MSRV | At least minor; state the policy and verify in CI |

## Reference Index

| File | Scope | Load when |
|---|---|---|
| [01-scalable-architecture.md](./references/01-scalable-architecture.md) | Workspace and crate layout, module trees, visibility, dependency direction, facades, cyclic-dependency recovery, test placement, enforcement | Designing or auditing the skeleton of a growing Rust codebase |
| [02-growth-and-extension-points.md](./references/02-growth-and-extension-points.md) | Ports and adapters, generic vs `dyn`, plugin and registry patterns, type-state, config layering, error taxonomy, concurrency boundaries, observability seams | Adding extension points or preparing a codebase for more teams and features |
| [03-multiplatform-targets.md](./references/03-multiplatform-targets.md) | Target matrix, `cfg` discipline, platform abstraction crates, conditional deps and features, cross toolchains, WASM, mobile, FFI, target CI | Making one codebase build and behave correctly on several targets |
| [04-tls-secure-transport.md](./references/04-tls-secure-transport.md) | rustls providers, post-quantum defaults, platform verifier, mTLS, ALPN/ECH, QUIC, 0-RTT, certificate rotation, secrets, handshake timeouts, TLS on WASM/mobile | Reviewing or modernizing TLS and secure transport boundaries |
| [05-api-evolution.md](./references/05-api-evolution.md) | Semver in Rust, public-API tooling, `#[non_exhaustive]`, sealed traits, builders, type-state, error surfaces, MSRV policy, expand-contract | Changing a published or shared API without breaking consumers |
| [06-incremental-refactoring.md](./references/06-incremental-refactoring.md) | Characterization tests, strangler pattern, module-to-crate extraction, commit strategy, codemods, dependency cleanup, rollback | Planning or executing a large refactor day by day |
| [07-verification-guardrails.md](./references/07-verification-guardrails.md) | CI gate matrix, lints, nextest, feature and target matrices, semver checks, supply chain, Miri/loom/mutants, benchmarks | Proving a refactor is safe and preventing regressions |
| [08-antipatterns-and-case-studies.md](./references/08-antipatterns-and-case-studies.md) | Antipattern catalog, before/after case studies, refactor decision tables, health metrics | Diagnosing a messy codebase or justifying a restructuring plan |

## Load Order

- Structural work: `01-scalable-architecture.md`, then `02-growth-and-extension-points.md`.
- Platform expansion: `03-multiplatform-targets.md`; load `04-tls-secure-transport.md` when transport or trust changes.
- API or publishable crate: `05-api-evolution.md`.
- Execution: `06-incremental-refactoring.md` during the work; `07-verification-guardrails.md` before and after.
- Audits and postmortems: `08-antipatterns-and-case-studies.md` to name the problem and choose the smallest fix.

## Port

- **Port id** — `skill://senior/rust-refactoring` (version in `metadata.port-version`).
- **Kind** — read-only reference pack; no side effects, no tools required.
- **Entrypoint** — this `SKILL.md`; depth lives in `references/`.
- **Load modes**
  1. Installed agent: `skill({ name: "rust-refactoring" })` in OpenCode; Claude Code reads `<skills-dir>/rust-refactoring/SKILL.md` (mirrored as `senior-rust-refactoring`).
  2. Orchestrator: read `SKILL.md`, then load only the references the task needs.
  3. Not installed: consumers MUST degrade gracefully using their embedded guidance and state the degraded mode. Never block on the pack.
- **Consumer contract** — `metadata.consumers` lists the agents that may load it; consumers reference it as `load skill senior-rust-refactoring (optional)`.
- **Stability** — `stable`; breaking changes bump `port-version` major.
