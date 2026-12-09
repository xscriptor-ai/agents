# Growth and Extension Points: Ports, Traits, Registries, Config, Errors

Scope: how to make a Rust codebase absorb new features, teams, and backends without rewriting its core. Covers when to abstract, ports and adapters, generic versus dynamic dispatch, enum versus trait modeling, plugin and registry patterns, type-state, configuration layering, error taxonomy, concurrency boundaries, feature flags, and observability seams.

## Principle: Abstract on the Third Use

- First use: write the concrete thing. Second use: tolerate duplication and notice the shape. Third use: extract the abstraction with two real implementations and a test suite that exercises both.
- Abstracting early produces speculative traits that encode the wrong axes of change. Rust makes refactoring cheap enough that waiting is rational.
- The exception is boundaries you already know will move: I/O, time, randomness, secrets, transport, and external services. Isolate those from day one behind small traits, because they are the sources of test friction.

## Ports and Adapters in Rust

A port is a consumer-owned trait describing what the application needs. An adapter is a provider-owned implementation.

```rust
// application crate
pub trait Clock: Send + Sync {
    fn now(&self) -> time::OffsetDateTime;
}

pub trait AccountRepository: Send + Sync {
    fn load(&self, id: AccountId) -> Result<Account, RepoError>;
    fn save(&self, account: &Account) -> Result<(), RepoError>;
}

// composition root
pub struct App<R: AccountRepository, C: Clock> {
    repo: R,
    clock: C,
}

impl<R: AccountRepository, C: Clock> App<R, C> {
    pub fn new(repo: R, clock: C) -> Self { Self { repo, clock } }
}
```

Guidance:

- Own the trait where it is consumed, not where it is implemented. The application crate owns `AccountRepository`; the Postgres crate implements it.
- Keep ports narrow and behavior-oriented (`load`, `save`), not storage-oriented (`execute_sql`).
- Put port contract tests in the port crate or a shared test crate; run the same suite against every adapter.
- Do not expose adapter types in port signatures. `sqlx::Error` must not leak into `RepoError`.
- Sealing a trait is a promise that downstream cannot implement it; do that only for closed sets.

## Generic versus `dyn`: A Decision Table

| Situation | Prefer | Why |
|---|---|---|
| One concrete type per binary, hot path, inlining matters | Generic / `impl Trait` | Static dispatch, no vtable |
| Runtime selection from config or a registry | `dyn Trait` behind `Arc`/`Box` | One compiled implementation of the caller |
| Test double at the edge of an application | Generic or `dyn` | Either works; generics keep tests monomorphized |
| Cross-crate public API with many potential implementors | `dyn`-friendly, object-safe trait | Avoids exposing generics everywhere |
| Heterogeneous collection | `Box<dyn Trait>` or enum | Generics cannot hold mixed types |
| Deep generic embedding in public types | Reconsider | Generic parameters become viral in signatures |

Object safety notes: methods returning `Self`, generic methods, and `async fn` without desugaring block `dyn`. Use `async-trait`, `#[trait_variant]`, or return boxed futures when you need dynamic async ports; prefer `dyn` only at coarse boundaries to avoid per-call allocation on hot paths.

## Enum versus Trait

| Set of variants | Model | Growth |
|---|---|---|
| Closed and owned by you | `enum` + exhaustive `match` | Adding a variant is a breaking change for downstream matches; `#[non_exhaustive]` if public |
| Closed but likely to grow | `enum` marked `#[non_exhaustive]` | Downstream must include a wildcard arm |
| Open to downstream implementors | Trait | New implementations require no core change |
| Performance-sensitive dispatch over a known set | `enum` dispatch | No vtable; compiler can inline |
| Plugin-style open set loaded at runtime | Trait object registry | Add implementations without rebuilding the core |

## Registries and Plugins

Three levels, in increasing cost:

1. **Static registry (recommended default).** Link-time registration with `inventory` or `linkme`:

```rust
pub trait Command: Send + Sync {
    fn name(&self) -> &'static str;
    fn run(&self, args: &[String]) -> Result<(), Error>;
}

inventory::collect!(&'static dyn Command);

fn find(name: &str) -> Option<&'static dyn Command> {
    inventory::iter::<&'static dyn Command>.into_iter().copied().find(|c| c.name() == name)
}
```

2. **Map registry.** A `HashMap<&'static str, Arc<dyn Factory>>` populated in the composition root. Explicit, testable, no linker magic; the default when registration order or configuration matters.
3. **Dynamic loading.** `libloading`/`abi_stable` or WASM plugins (`wasmtime`, Extism) for untrusted or third-party code. Costs: ABI/version compatibility, unsafe loading, sandboxing, and a capability model. Use only when plugins must ship independently and are not trusted.

Rules:

- A plugin boundary is a public API with its own semver. Version the plugin interface explicitly; do not let the internal trait leak.
- Plugins must be able to fail without taking down the host: wrap calls, enforce timeouts, and isolate panics (`catch_unwind` only at the boundary, with `panic = "abort"` implications understood).
- Prefer configuration-driven selection over feature-flag combinatorial explosion.
- Document lifecycle: discovery, initialization order, shutdown, and capability/permission model.

## Type-State for Valid Transitions

Type-state encodes protocol or lifecycle invariants in the type system:

```rust
pub struct Disconnected;
pub struct Connected { session: Session }

pub struct Client<S> { state: S, /* ... */ }

impl Client<Disconnected> {
    pub fn connect(self) -> Result<Client<Connected>, Error> { /* ... */ }
}

impl Client<Connected> {
    pub fn request(&self) -> Result<Response, Error> { /* ... */ }
}
```

Use it when invalid states are expensive or dangerous (protocol handshakes, TLS/cert setup, payment flows, builders). Costs: more types, harder error recovery, generic signatures. Do not use it for ordinary configuration; a validated config struct is simpler.

## Configuration Layering

- Layer: compiled defaults -> config file -> environment -> CLI flags. Later sources override earlier ones; document precedence.
- Parse into a typed struct once at startup; validate invariants (ranges, required pairs, URLs, TLS materials) before any task starts.
- No global mutable configuration. Immutable config behind `Arc` or a `OnceLock` initialized at boot is acceptable when injection is impractical.
- Secrets come from a secret store or files with restrictive permissions; config structs hold `SecretString`-style wrappers, not `String`, and redact in `Debug`.
- Keep environment variable names stable and prefixed; tests should not depend on ambient environment.
- Fail closed: an invalid TLS trust configuration or missing secret must abort startup, not silently fall back to insecure behavior.

## Error Taxonomy

| Layer | Error type | Rules |
|---|---|---|
| Domain | Small `thiserror` enums | No external error types; invariants expressed as variants |
| Application/use case | `thiserror` enum wrapping domain errors | One variant per actionable outcome; `#[source]` preserved |
| Adapter | Internal error enum | Maps driver errors to application errors at the edge; logs driver detail once |
| Binary boundary | `anyhow::Result` | Context chains allowed; never crosses a library API |
| Public API | Stable, `#[non_exhaustive]` error enums | Adding variants must stay non-breaking via wildcard contract |

- Do not `map_err(|_| ...)` and discard the source; preserve the chain for diagnostics.
- Do not log and return; choose one. Log at the boundary that decides, attach context on the way up.
- Separate retryable from terminal errors explicitly. A typed `Retryable` wrapper or method is clearer than matching strings.
- Error messages are user-facing contracts for a library; test them if they are documented.

## Concurrency Boundaries

- Ownership is the architecture: decide which component owns each piece of state before choosing a primitive.
- Prefer message passing (`mpsc`, `watch`, actor loop) over shared `Mutex` graphs across modules. `Arc<Mutex<AppState>>` is a design smell when it spans features.
- Bound queues and make backpressure explicit; unbounded channels convert overload into memory exhaustion.
- Every spawned task has an owner, a join path, and a shutdown signal. Use `JoinSet`/`TaskTracker` or a supervisor loop; do not detach fire-and-forget tasks.
- Blocking work (file I/O, CPU-heavy transforms, blocking clients) goes to `spawn_blocking` or a dedicated executor, never onto the async runtime thread.
- No lock guard is held across `.await`. If you need it, restructure ownership or use an async-aware primitive.
- For shared read-mostly state, prefer `arc-swap` to `RwLock` when writers are rare; atomic swaps avoid reader contention and poisoning.

## Observability Seams

- Instrument at boundaries: inbound requests, outbound calls, DB queries, queue handlers, TLS handshakes, and background jobs.
- Emit `tracing` spans with stable names and low-cardinality fields; put IDs in fields, not in span names.
- Metrics belong near decisions (retries, fallbacks, queue depth, circuit state), not sprinkled in domain logic.
- Do not log secrets, tokens, private keys, certificate bodies, or full request bodies. Redaction is a type-level concern.
- Keep telemetry behind a trait when it must be testable or swappable; otherwise a direct `tracing` dependency on the application crate is acceptable.

## Feature Flags for Growth

- Features are additive capabilities (`postgres`, `otel`, `tls-ring`), never mutually exclusive layers. If only one backend may exist, select it in the composition root, not with `cfg`.
- Use `dep:` syntax for optional dependencies so implicit features do not appear.
- Check `cargo-hack --feature-powerset` (or a curated matrix) in CI; exponential growth is a sign to simplify.
- Document the supported feature set in the README; unsupported combinations are bugs, not user choices.

## Growth Checklist

1. Name the axis of change you are designing for (backend, platform, transport, policy) and the second real use case.
2. Put the port where it is consumed; keep it narrow and behavior-oriented.
3. Choose generic, enum, or `dyn` with the table above; do not default to `dyn` everywhere.
4. Isolate I/O, time, randomness, and secrets behind traits with deterministic test doubles.
5. Add a typed, validated config struct and a fail-closed startup path.
6. Define the error taxonomy per layer and preserve sources.
7. Decide ownership and concurrency per component; bound queues and tasks.
8. Add observability at the boundaries you created.
9. Add contract tests for every port and every adapter.
10. Document the extension point, its stability, and its versioning contract.
