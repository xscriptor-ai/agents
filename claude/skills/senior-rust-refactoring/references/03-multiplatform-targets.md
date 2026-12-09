# Multiplatform Rust: Targets, cfg, Platform Layers, WASM, Mobile, FFI

Scope: structuring one Rust codebase to build and behave correctly across server, desktop, browser/WASM, Android, iOS, and embedded-adjacent targets, without turning business logic into a pile of `#[cfg]`. Covers target strategy, cfg discipline, platform abstraction crates, conditional dependencies and features, cross toolchains, FFI boundaries, and target CI.

## Strategy First

- Decide the target matrix before writing platform code. Every target you promise is a CI job, a support contract, and a testing burden.
- Tier the matrix: tier 1 (main development and release targets), tier 2 (build/check must pass, tests where feasible), tier 3 (best effort, may be community-supported). Use the same tier names as Rust's platform support documentation and verify the current list upstream.
- Keep the core portable. Platform code belongs at the edges behind narrow abstractions; domain logic must compile for every target without conditional imports.
- The browser is not a native target. WASM has no raw sockets, no threads unless the host enables them, no filesystem by default, and no direct TLS. Those concerns belong to the host (browser or WASI runtime).

## cfg Discipline

Use the most specific predicate that expresses the requirement:

| Predicate | Use for |
|---|---|
| `target_os = "linux"` | OS APIs and packaging |
| `target_family = "unix"` | POSIX-like behavior shared by Linux/macOS/BSD |
| `target_arch = "aarch64"` | Instruction-set-specific code |
| `target_env = "musl"` | Libc/linker differences |
| `target_vendor = "apple"` | Apple-specific integration |
| `target_pointer_width = "64"` | Layout assumptions |
| `target_feature = "avx2"` | Runtime-dispatched intrinsics (not architecture) |
| `feature = "..."` | Optional capabilities, never OS selection |

Rules:

- Platform selection uses target `cfg`, not Cargo features. Features are additive capabilities; target triples are a fact of the build.
- Contain `#[cfg]` in a small number of modules (a `sys` or `platform` layer) and expose a target-agnostic API to the rest of the crate.
- Prefer `cfg!()` for small value-level decisions and `#[cfg]` for compilation boundaries.
- Declare custom cfg values in the build script (`cargo::rustc-check-cfg=cfg(has_foo)`) or via `cfg_aliases`; Cargo's `unexpected_cfgs` lint otherwise flags typos (and typos are how platform bugs hide).
- Avoid negative `not(...)` chains in business logic. If you need three `not`s to express behavior, the abstraction is in the wrong place.

```rust
// crates/platform-api/src/lib.rs
pub trait Clipboard: Send + Sync {
    fn get_text(&self) -> Result<String, PlatformError>;
    fn set_text(&self, text: &str) -> Result<(), PlatformError>;
}

// apps/desktop/src/main.rs
#[cfg(target_os = "linux")]
fn clipboard() -> std::sync::Arc<dyn platform_api::Clipboard> {
    std::sync::Arc::new(platform_linux::Clipboard::new())
}
```

## Platform Abstraction Layers

A three-layer shape that scales:

```text
domain              (no platform deps)
  ^
platform-api        (traits, handle types, normalized errors)
  ^
platform-unix  platform-windows  platform-wasm  platform-mobile
  ^
apps/desktop  apps/cli  apps/web
```

Guidance:

- Normalize errors at the platform boundary (`PlatformError`), not at the call site.
- Normalize paths, handles, and permissions at the boundary; do not leak `std::os::windows::fs::FileExt` into portable code.
- If only one or two functions differ, a private `sys` module inside the consuming crate is enough. Do not create crates for hypothetical reuse.
- Avoid runtime detection when compile-time selection is enough, and vice versa: CPU features usually need runtime dispatch; OS selection is usually compile-time.
- Keep platform-specific dependencies target-scoped in `Cargo.toml` so other targets do not compile them.

```toml
[target.'cfg(unix)'.dependencies]
rustix = { version = "1", features = ["fs", "net"] }

[target.'cfg(windows)'.dependencies]
windows-sys = { version = "0.61", features = ["Win32_Foundation", "Win32_System_Threading"] }

[target.'cfg(target_arch = "wasm32")'.dependencies]
wasm-bindgen = "0.2"
web-sys = { version = "0.3", features = ["Window", "Navigator"] }
```

Prefer maintained system crates: `windows-sys` over `winapi`, `rustix` over raw `libc` where it covers your needs, `dirs`/`directories` for platform paths, and `web-time` for WASM-compatible time.

## Conditional Dependencies and Features

- Target-specific dependencies belong under `[target.'cfg(...)'.dependencies]`, not behind a feature.
- Optional capabilities use features with `dep:` syntax; workspace inheritance keeps versions aligned.
- Avoid a `platform` feature that enables one OS or another; it breaks feature unification when two crates in the graph want different platforms.
- Feature unification can silently enable a target-specific dependency's features everywhere. Check with `cargo tree -e features -i <crate>` and `cargo hack --feature-powerset`.
- For large workspaces, `cargo-hakari` (workspace-hack) can collapse feature unification into one crate; measure the tradeoff and document it.
- `resolver = "3"` (edition 2024 default) respects `rust-version` and improves MSRV-aware resolution; verify behavior in your workspace.

## Cross Toolchains

| Target family | Practical tooling |
|---|---|
| Linux musl (static) | `x86_64-unknown-linux-musl` + `cross` or `cargo-zigbuild`; test in a musl container |
| Linux foreign arch | `cross` (Docker/QEMU) for check/test; native runners for release |
| Windows from Linux | `cargo-zigbuild` or `cargo-xwin` (MSVC SDK) |
| macOS/iOS | Build on macOS runners; `cargo-zigbuild` can cross-link some cases; signing is host-only |
| Android | `cargo-ndk`, NDK toolchains, `aarch64-linux-android`/`armv7-linux-androideabi` |
| Browser WASM | `wasm32-unknown-unknown`, `wasm-pack`, `wasm-bindgen`, `wasm-opt` |
| WASI | `wasm32-wasip1` (preview 1) or `wasm32-wasip2`; verify host capabilities |

- Pin the linker and sysroot configuration in `.cargo/config.toml` per target.
- Prefer `cargo check --target` for breadth in PR CI and reserve full builds/tests for release or nightly jobs.
- Cross-compiled binaries are not tested by the compiler. Put foreign-target tests behind a tier-2 job or a QEMU/emulator smoke test.

## WASM

- Choose the runtime contract first: browser (`wasm32-unknown-unknown` + `wasm-bindgen`) or WASI (`wasm32-wasip1`/`wasip2`). They have different capabilities and packaging.
- Keep the core crate free of browser APIs. The WASM adapter depends on `wasm-bindgen`/`web-sys` and exposes a small `#[wasm_bindgen]` facade.
- No blocking I/O, no OS threads by default, no `std::time::Instant` assumptions; use `web-time` and `gloo` timers, or the host's async bridge.
- TLS, DNS, cookies, and proxies belong to the browser. Do not link rustls into browser WASM to make HTTPS calls; call `fetch`/WebSocket APIs.
- Watch binary size: `wasm-opt -Oz`, `twiggy`, avoid pulling in regex/chrono-heavy stacks; feature-gate heavy code.
- Panics and memory: understand the host's behavior; `console_error_panic_hook` for diagnostics, bounded memory growth, and explicit cleanup of JS handles.
- For WASI, verify the host provides clocks, randomness, stdio, and networking as needed; many runtimes do not provide raw sockets.

## Mobile

- Android and iOS are cross-compiled targets with host-language build systems. The Rust boundary should be small and stable.
- `uniffi` is the default for exposing Rust APIs to Kotlin and Swift; it generates bindings and handles types, errors, and async (verify current support for your async runtime).
- For Flutter, `flutter_rust_bridge`; for Node, `napi-rs`; for Python, `pyo3`; for C/C++, `cbindgen` or `cxx`.
- JNI directly is possible but verbose and error-prone: JNI calls must not panic across the boundary, local references must be managed, and thread attachment matters.
- iOS: build static libraries or XCFrameworks per architecture; respect app lifecycle, background restrictions, and keychain/secure enclave integration.
- Android: use `cargo-ndk`, produce `.so` files per ABI, and handle `System.loadLibrary` initialization; respect Doze/background limits.
- TLS on mobile: prefer rustls plus `rustls-platform-verifier`, which integrates with Android TrustManager and iOS/macOS Security.framework; see `./04-tls-secure-transport.md`.

## Desktop and OS Integration

- Paths: never assume `/`, `\`, case sensitivity, or UTF-8. Use `Path`/`PathBuf`, `camino` for UTF-8-only boundaries, and platform directories for config/cache/data.
- Files: atomic writes (temp file + rename), file locking, permissions, and symlink behavior differ per OS. Use maintained crates or `rustix`/`windows-sys` wrappers.
- Process and signals: Unix signals versus Windows console/event APIs; abstract behind a supervisor or service layer.
- Services: systemd (Linux), launchd (macOS), Windows Services. Keep service integration in a platform adapter, not in the core.
- Configuration and secrets: OS keychains (Secret Service, Keychain, Credential Manager) via a platform adapter; filesystem fallback with restrictive permissions.
- Line endings, locale, and console encoding are host concerns; normalize at the edge.

## FFI Boundaries

- Every FFI boundary is an unsafe, semver-versioned contract. Keep it tiny, documented, and covered by tests.
- Use `#[unsafe(no_mangle)]`/`#[unsafe(export_name = ...)]` in edition 2024; `#[no_mangle]` requires an unsafe attribute now.
- Prefer `cbindgen` for C headers, `cxx` for safe C++ interop, `uniffi` for mobile, `pyo3` for Python, `napi-rs` for Node, `wasm-bindgen` for web.
- Panics must not cross `extern "C"`: either compile with `panic = "abort"` for that boundary or wrap with `catch_unwind` and convert to an error code.
- Ownership across FFI: define who frees. Prefer opaque pointers with explicit create/destroy functions; never hand Rust references to foreign code with implicit lifetimes.
- `repr(C)` only for FFI structs; no Rust enums with payloads unless the ABI is explicitly defined (or `repr(C)` with a tag).
- ABI stability: version the interface, add function pointers at the end of vtables, and never change struct layout in place. Document the compatibility policy.

## Target CI

Minimum useful matrix:

| Job | Command | Frequency |
|---|---|---|
| Host lint/test | `cargo clippy --workspace --all-targets --all-features -- -D warnings`, `cargo nextest run --workspace` | Every PR |
| Feature powerset | `cargo hack --feature-powerset --depth 2 check` | Every PR or nightly |
| Tier-1 targets | `cargo check --workspace --target <triple>` | Every PR |
| Tier-2 targets | `cargo check`/`cross check`, QEMU smoke tests | Nightly/release |
| WASM | `cargo check --target wasm32-unknown-unknown`, `wasm-pack test --headless` | Every PR |
| Mobile | `cargo ndk -t arm64-v8a build`, XCFramework build on macOS | Release or dedicated job |
| MSRV | `cargo +<msrv> check --workspace --all-features` | Every PR or daily |

Cache toolchains and target artifacts; keep target matrices in a reusable workflow to avoid drift between repositories.

## Multiplatform Refactor Checklist

1. Write the target matrix and tiering; delete targets you do not actually support.
2. Find every `#[cfg]` in the repository and classify it: OS, architecture, feature, or test-only.
3. Move OS/target conditionals into a `sys`/platform layer with a target-agnostic API.
4. Move target-specific dependencies under `[target.'cfg(...)'.dependencies]`.
5. Replace mutually exclusive platform features with composition-root selection or target `cfg`.
6. Verify `cargo check` per target and a feature powerset; fix unexpected-cfg warnings.
7. Add WASM/mobile/FFI adapters only at the edges; keep the core portable.
8. Add target CI jobs and a smoke test for each promised target.
9. Document supported targets, installation artifacts, and platform limitations.
10. Re-run `cargo tree --target <triple>` to confirm platform dependencies do not leak into other targets.
