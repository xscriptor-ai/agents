# TLS and Secure Transport in Rust: Current Stack and Refactoring Guide

Scope: the TLS boundary in a Rust application or library, with the 2026 rustls stack. Covers crypto providers, post-quantum defaults, trust stores, server and client configuration, mTLS, ALPN, ECH, QUIC, 0-RTT, certificate rotation, secrets, handshake timeouts, multiplatform behavior, testing, and migration away from OpenSSL/native-tls. Version numbers are floors observed at the time of writing; verify upstream before pinning.

## Current Baseline (December 2026)

| Crate | Line | Notes |
|---|---|---|
| `rustls` | 0.23.48+ | TLS 1.2/1.3, `aws-lc-rs` default provider, PATs/ML-KEM, ECH, QUIC API |
| `aws-lc-rs` | 1.19+ | Default crypto provider; FIPS option; post-quantum key exchange and ML-DSA |
| `tokio-rustls` | 0.26.6+ | Async client/server streams; `LazyConfigAcceptor`; error propagation fixes |
| `hyper-rustls` | 0.27.10+ | Hyper connector; platform-verifier and webpki roots features |
| `rustls-platform-verifier` | 0.7.1+ | OS verifier on Windows/macOS/iOS/Android; fallback webpki on Linux/WASM |
| `webpki-roots` | 1.x | Static Mozilla roots for containers and deterministic deployments |
| `rustls-pki-types` | 1.x | `CertificateDer`, `PrivateKeyDer`, PEM parsing |
| `rcgen` | current | Test certificate generation; verify API version upstream |

Key 0.23 line changes to know:

- `aws-lc-rs` is the default provider; `ring` remains available but its provider is deprecated as of 0.23.48 because ring does not support post-quantum algorithms.
- The `aws-lc-rs` provider prefers `X25519MLKEM768` regardless of crate features; the old `prefer-post-quantum` feature is now a no-op. P-384 is preferred over classical X25519/P-256 in both built-in providers.
- ML-DSA certificate verification is enabled by default in the aws-lc-rs provider (0.23.44), and ML-KEM-1024 was added (0.23.37). ML-DSA is for private PKI; public WebPKI trust is not ML-DSA yet.
- ECH support and padding were fixed through the line (0.23.40); QUIC config checks and key-schedule alignment were tightened (0.23.47, 0.23.48).
- The 0.23.46 release fixed several security-relevant issues (Brotli allocation, secret-bearing `Debug`, ECH rejection, early-data handling). Treat 0.23.48 as the minimum for new work.
- `KeyLogFile` now creates owner-only files; it is still a debugging tool and must not be enabled in production by default.

## Provider Model

Rustls separates protocol logic from cryptography through `CryptoProvider`:

- The process default is installed once: `rustls::crypto::aws_lc_rs::default_provider()` then `CryptoProvider::install_default(provider)`. Call it before building configs; otherwise `ClientConfig::builder()` may install from crate features or panic.
- For explicit control, build with `ClientConfig::builder_with_provider(Arc::new(provider)).with_safe_default_protocol_versions()?`.
- Libraries should not install a process-global provider as a side effect. Accept a provider from the application or use `builder_with_provider`; applications own process-wide policy.
- Multiple providers in one process are possible only via explicit builders; the global default can be installed exactly once.
- Provider choice is a security and compliance decision: default `aws-lc-rs`, FIPS via the `fips` feature/provider where required, third-party providers only with a reviewed compliance story.
- Do not mix protocol versions or providers per connection without a documented reason; it complicates testing and audit.

## Trust Stores: Pick Deliberately

| Store | Use when | Tradeoffs |
|---|---|---|
| `rustls-platform-verifier` | Client apps on Windows/macOS/iOS/Android; enterprise and proxy environments | OS updater and policy, revocation where supported; Linux/WASM fall back to webpki |
| `webpki-roots` (static) | Containers, servers, reproducible builds, controlled clients | You ship root updates; no system-local roots |
| `rustls-native-certs` | Linux/Windows/macOS when you need the system bundle inside webpki | Roots treated equally; no OS trust annotations |
| Private roots | Internal service mesh, private PKI | You own rotation and revocation |
| Custom verifier | Pinning, special revocation, test harnesses | Hardest to get right; highest risk |

Guidance:

- `rustls-platform-verifier` is the best default for client-side libraries and applications on common operating systems: it uses the OS trust decisions, supports system-local roots, and handles revocation on Windows/macOS/iOS/Android.
- On Linux/BSD the platform verifier loads the system bundle once at startup; it does not provide CRL-based revocation. If you need revocation there, build a `WebPkiServerVerifier` with CRLs.
- For frequently redeployed containers, static `webpki-roots` is often more predictable than a base image CA bundle. See the platform-verifier README for the deployment tradeoff table.
- Android requires Gradle setup and a Kotlin component; the 0.7 line moved to a GitHub-hosted Maven repository and added CRL support. A version mismatch between the Rust crate and the Android component can crash at runtime, so keep them in lockstep.
- Certificate pinning is a last-resort control. Pin SPKI hashes with a custom verifier only for high-assurance clients, always include a backup pin and rotation plan, and never treat pinning as a replacement for PKI validation.

## Client Configuration

Minimal modern client:

```rust
use std::sync::Arc;
use rustls::{ClientConfig, RootCertStore};

fn client_config(roots: RootCertStore) -> Arc<ClientConfig> {
    let mut cfg = ClientConfig::builder()
        .with_root_certificates(roots)
        .with_no_client_auth();
    cfg.alpn_protocols = vec![b"h2".to_vec(), b"http/1.1".to_vec()];
    Arc::new(cfg)
}
```

With the platform verifier:

```rust
use rustls::ClientConfig;
use rustls_platform_verifier::ConfigVerifierExt;

let cfg = ClientConfig::with_platform_verifier();
```

Checklist:

- Set ALPN explicitly when the peer requires it (HTTP/2, gRPC, custom protocols). An empty ALPN list is correct only when the server does not care.
- Set a handshake timeout around connect/accept. Rustls processes I/O incrementally; a stalled peer can hold resources indefinitely. `tokio::time::timeout` around the handshake is the simple answer.
- Do not disable certificate verification outside tests. If you must, use `dangerous_configuration`-style APIs behind a feature that cannot be enabled in release builds; wrap it so the escape hatch is auditable.
- Client authentication (mTLS) uses `.with_client_auth_cert(certs, key)`; client certificates and keys are secrets and follow the same handling rules as server keys.
- Resumption is enabled by default on the client side; server-side resumption requires a ticketer or session storage. Resumption tickets are bearer secrets: never log or persist them in plaintext.
- 0-RTT/early data: do not enable it unless replay is acceptable or application-level replay protection exists. Never send non-idempotent requests as early data.

## Server Configuration

```rust
use rustls::ServerConfig;
use rustls::pki_types::{CertificateDer, PrivateKeyDer};

fn server_config(
    chain: Vec<CertificateDer<'static>>,
    key: PrivateKeyDer<'static>,
) -> std::sync::Arc<ServerConfig> {
    let mut cfg = ServerConfig::builder()
        .with_no_client_auth()
        .with_single_cert(chain, key)
        .expect("valid certificate chain and key");
    cfg.alpn_protocols = vec![b"h2".to_vec(), b"http/1.1".to_vec()];
    std::sync::Arc::new(cfg)
}
```

Checklist:

- Load the full chain in leaf-to-root order; a missing intermediate is the most common handshake failure.
- Match private key type (PKCS#8, PKCS#1, SEC1) to the parser; prefer PKCS#8 for new deployments.
- Use TLS 1.3 by default; keep TLS 1.2 only for known legacy peers and plan removal. Set `alpn_protocols` to exactly what the application serves.
- Enable session resumption deliberately: stateless tickets require key rotation and a ticketer; stateful storage needs eviction and memory bounds.
- Set `max_early_data_size` only if you implement replay protection for the application protocol.
- SNI: use `LazyConfigAcceptor` for per-name configs or a custom `ResolvesServerCert`; return a clear error for unknown names instead of falling back to a default certificate when tenancy requires isolation.
- Hot-reload certificates through a resolver (`ResolvesServerCert` + `arc-swap`); never rebuild the listener or drop live connections to rotate a certificate.
- mTLS: build a client verifier with the right roots and revocation policy. Optional client auth must be intentional; if identity is required for authorization, reject unauthenticated peers at the application layer.
- Bound handshake concurrency and set timeouts. A TLS accept loop without limits is a denial-of-service surface.

## mTLS and Identity

- Model identity explicitly: client certificate subject/SAN, SPIFFE ID, or a verification result mapped to a principal. Do not infer authorization from "TLS succeeded".
- Use `WebPkiClientVerifier::builder(roots)` and configure CRLs if you need revocation. `rustls` does not fetch CRLs for you; provide them or rely on the platform verifier where supported.
- Rotate client certificates on a schedule and support overlap windows; servers must trust old and new roots during rotation.
- For service meshes, decide whether mTLS terminates at the sidecar or in-process. In-process means your application owns identity and rotation; sidecar termination means the app must trust the mesh's identity headers only from the local proxy.
- Never log certificate bodies or private keys. Log fingerprints, subjects, and serial numbers when needed for diagnosis.

## ALPN, ECH, Post-Quantum

- ALPN is mandatory for HTTP/2 and QUIC; configure it on both client and server. A mismatch fails the handshake or downgrades silently, depending on the peer.
- ECH (Encrypted Client Hello) is supported by rustls 0.23; the 0.23.40+ fixes matter. ECH requires DNS HTTPS records and a cooperating server; treat it as an availability feature with fallback, not as a replacement for TLS authentication.
- Post-quantum key exchange (`X25519MLKEM768`) is preferred by the default aws-lc-rs provider. This is a hybrid key exchange; certificate signatures remain classical in the public WebPKI. ML-DSA certificates are available for private PKI with aws-lc-rs and are enabled by default there.
- Do not disable post-quantum groups to "improve compatibility" without a measured peer matrix; the hybrid group is designed to interoperate with classical peers that ignore the extra share.
- Crypto-policy environments (FIPS, CNSA) must validate the provider and certificate algorithms; `require_ems` defaults follow the provider's FIPS status in 0.23.40+, so do not override it casually.

## QUIC

- QUIC uses rustls through `quinn` (verify current version upstream). Configure ALPN, trust, and client auth exactly as for TLS over TCP; QUIC adds its own transport parameters.
- The 0.23.47/0.23.48 QUIC API changes (`check_quic`, `quic_initial_suite`, `read_hs_in_space`) close encryption-level confusion bugs. Use a QUIC integration that tracks these releases.
- 0-RTT in QUIC has the same replay risk as TLS 1.3 early data; only replay-safe requests may use it, and servers must bound and validate early data.
- Certificate rotation and SNI resolution apply unchanged; hot-reload must keep the QUIC endpoint alive.

## Handshake Timeouts, Limits, and Hardening

- Timeout the full handshake (TCP connect, TLS handshake, ALPN negotiation) and the first application byte. Distinguish handshake timeout from request timeout in metrics.
- Bound concurrent handshakes per listener and per peer; use a semaphore or accept queue limit.
- Set a maximum certificate chain size and reject oversized records at the transport layer. TLS libraries handle protocol limits, but application wrappers can reintroduce unbounded buffering.
- Disable renegotiation-era assumptions (TLS 1.3 has none) and do not implement custom record framing.
- Treat TLS alerts as protocol outcomes, not panics; map them to typed errors and metrics.

## Secrets and Key Material

- Type private keys and passwords with wrappers that redact `Debug` and implement `Zeroize`/`ZeroizeOnDrop` (`secrecy`, `zeroize`). Do not pass raw `String`/`Vec<u8>` around.
- Read keys from files with restrictive permissions or a secret manager; never from command-line arguments or environment variables visible in process listings when avoidable.
- Do not enable `KeyLogFile` in production. In tests, keep key logs in temporary directories and delete them.
- Never log secrets, session tickets, early-data contents, or full certificate bodies. Error chains can leak paths and configuration; review what `Display`/`Debug` exposes.
- Memory locking is platform-specific and usually not worth it outside high-assurance environments; rely on process isolation and zeroization instead.

## Multiplatform TLS

| Target | Guidance |
|---|---|
| Linux server | rustls + `aws-lc-rs`; static or system roots; OpenSSL only for legacy interop behind an adapter |
| Linux desktop | rustls + `rustls-platform-verifier` (system bundle) or static roots |
| Windows/macOS desktop | rustls + `rustls-platform-verifier`; do not link OpenSSL just for TLS |
| iOS/Android | rustls + `rustls-platform-verifier`; follow the Android Gradle setup and version lockstep |
| Browser WASM | No raw TLS: use `fetch`/WebSocket; the browser owns trust, ALPN, and HTTP/2/3 |
| WASI | Verify host networking and TLS; do not assume sockets or a system trust store |
| Embedded | rustls with a custom provider and constrained memory; no_std support depends on the provider and allocator |

Avoid `native-tls`/OpenSSL by default in cross-platform products: it drags system libraries, complicates static builds and mobile packaging, and has a different trust model per platform. If a peer requires OpenSSL-specific behavior, isolate `native-tls` behind a transport adapter and keep the rest of the codebase on rustls.

## Testing TLS

- Unit-test configuration construction: ALPN values, provider installation, verifier wiring, timeouts, and error mapping.
- Use `rcgen` to generate a private CA, server, and client certificates in tests; test successful and failing handshakes (expired, wrong name, untrusted root, missing EKU, revoked).
- Spin up a `tokio-rustls` server in integration tests and assert the negotiated ALPN protocol, peer certificates, and mTLS identity.
- Test certificate rotation by swapping the resolver's Arc while a connection is live and verifying new connections use the new certificate.
- Keep an external scan out of the unit test suite; `sslyze`, `testssl.sh`, or platform scanners belong in a scheduled security job.
- Run `cargo deny check advisories` (and `cargo audit` if used) in CI; the rustls 0.23.45/0.23.46 advisory history shows why pinning a floor matters.
- For QUIC, add an end-to-end test with `quinn` using the same config; verify ALPN and client auth.

## Migration Playbook (native-tls/OpenSSL to rustls)

1. Inventory every TLS call site: clients, servers, mTLS, proxies, test certificates, and trust configuration.
2. Choose the trust model per surface: platform verifier, static roots, or private roots.
3. Install the provider once at startup; remove OpenSSL initialization (`openssl-probe`, vendored OpenSSL config) when the last consumer is gone.
4. Move the HTTP stack to `hyper-rustls`/`reqwest` with rustls features; set ALPN and HTTP version explicitly.
5. Convert mTLS identity and verifier configuration; test rotation and revocation.
6. Replace test certificates with `rcgen` fixtures; remove any `danger_accept_invalid_certs` from production paths.
7. Run the old and new stacks in parallel only with a clear rollback plan; compare handshake metrics and failure rates.
8. Add a dependency ban on `openssl`/`native-tls` in `cargo-deny` once migration is complete, with a documented exception path.

## TLS Refactor Checklist

1. Pin `rustls >= 0.23.48`, `tokio-rustls >= 0.26.6`, `hyper-rustls >= 0.27.10`, `rustls-platform-verifier >= 0.7.1`; verify current releases upstream.
2. Install one explicit provider at the composition root; remove implicit provider selection from libraries.
3. Choose and document the trust store per client/server surface; no "system defaults" by accident.
4. Set ALPN, TLS version policy, and handshake/request timeouts explicitly.
5. Configure resumption and 0-RTT deliberately; default to no early data.
6. Implement certificate rotation through a resolver; test it live.
7. Type and redact secrets; remove key logging and debug escapes from production paths.
8. Test failing handshakes, mTLS identity, ALPN, rotation, and revocation policy.
9. Add advisory/supply-chain checks and a minimum-version floor in CI.
10. Re-verify on every promised target, including the platform verifier's mobile setup.
