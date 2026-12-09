---
name: senior-rust-crypto
description: 'Rust crypto and secrets pack (2026): rustls 0.23 + aws-lc-rs 1.19, RustCrypto
  primitives (sha2, aes-gcm, chacha20poly1305, ed25519-dalek, x25519-dalek, hkdf,
  hmac, pbkdf2, argon2), rand 0.10, secrecy 0.10, zeroize 1.9, jsonwebtoken 12, oauth2
  5, openidconnect 4, rcgen 0.14. Covers TLS, AEAD, signatures, password hashing,
  key management, secret hygiene, JWT/OIDC, and common misuse. Use when adding cryptography,
  TLS, authentication, or secret handling to Rust.'
---

# Rust Cryptography and Secrets

Reference pack for correct, current use of crypto in Rust: TLS, AEAD, signatures, KDFs, password hashing, randomness, secret hygiene, and token auth. Depth lives in `references/`.

## Baseline (2026)

- **rustls 0.23.x** with **aws-lc-rs 1.19.x** (default provider) or `ring 0.17`; avoid OpenSSL unless required.
- **RustCrypto**: `sha2` 0.11, `aes-gcm` 0.11, `chacha20poly1305` 0.11, `ed25519-dalek` 3.0, `x25519-dalek` 3.0, `hkdf` 0.13, `hmac` 0.13, `pbkdf2` 0.13, `argon2` 0.6.
- **rand 0.10** / `rand_core` 0.10 / `getrandom` 0.4 for entropy.
- **secrecy 0.10** + **zeroize 1.9** for secret handling.
- **jsonwebtoken 12**, **oauth2 5**, **openidconnect 4**, **rcgen 0.14**, `webpki-roots 1.0`, `rustls-platform-verifier 0.7`.
- Versions move; pin and verify upstream. Never hand-roll cryptography.

## Non-Negotiable Core Rules

1. **Do not invent crypto.** Use vetted crates and their high-level APIs; composition of primitives is where catastrophic bugs live.
2. **AEAD only for symmetric encryption.** AES-GCM or ChaCha20-Poly1305 with a random nonce; never reuse a (key, nonce) pair. See `./references/01-tls-and-primitives.md`.
3. **Passwords use a memory-hard KDF.** Argon2id with current parameters (or scrypt/bcrypt via vetted crates). Never raw SHA/MD5, never unsalted, never fast hashes. See `./references/02-secrets-auth.md`.
4. **CSPRNG for everything secret.** `OsRng`/`getrandom`/`rand::rngs::SysRng`; never `thread_rng` for long-term keys, never timestamps/`rand` with a fixed seed.
5. **Constant-time comparisons** for tags/MACs/tokens (`subtle::ConstantTimeEq`), never `==` on secrets.
6. **TLS verification on.** Do not disable certificate or hostname verification; use `rustls-platform-verifier` or a maintained root store.
7. **Secrets never leak.** `secrecy::SecretString`, `Zeroize` on drop, redacted `Debug`, no logging/cloning into `String` casually.
8. **Validate JWT/OIDC fully:** algorithm allow-list, signature, `exp`/`nbf`/`iat`, `aud`, `iss`, and key rotation. Never accept `alg: none` or a token-chosen algorithm.

## Decision Tables

### TLS

| Need | Use |
|---|---|
| Client/server TLS in Rust | `rustls` 0.23 + aws-lc-rs |
| System trust store | `rustls-platform-verifier` |
| Web PKI roots | `webpki-roots` (or platform verifier) |
| Test certs | `rcgen` 0.14 |
| Legacy requirement | OpenSSL (document why) |

### Symmetric encryption

| Need | Primitive |
|---|---|
| Authenticated encryption | AES-256-GCM or ChaCha20-Poly1305 |
| Nonce-misuse resistance | XChaCha20-Poly1305 (24-byte nonce) |
| Key derivation from password | Argon2id |
| Key derivation from key material | HKDF-SHA256 |
| Message authentication | HMAC-SHA256 (or AEAD) |
| Hashing | SHA-256/512 (BLAKE3 for non-standard use) |

### Signatures / key exchange

| Need | Crate |
|---|---|
| Ed25519 signatures | `ed25519-dalek` 3.0 |
| X25519 ECDH | `x25519-dalek` 3.0 |
| TLS certificates | `rustls`/`rcgen` |
| Post-quantum (experimental) | track `rustls`/`aws-lc-rs` PQ support; do not DIY |

### Secrets

| Need | Use |
|---|---|
| Hold a secret in memory | `secrecy::SecretString`/`SecretBox` |
| Wipe buffers | `zeroize` / `Zeroizing<T>` |
| Compare secrets | `subtle::ConstantTimeEq` |
| Config secrets | env/secret manager + `secrecy` |
| Password hash | Argon2id PHC string |

## Reference Index

| File | Scope | Load when |
|---|---|---|
| `./references/01-tls-and-primitives.md` | rustls client/server, providers, roots, ALPN, mTLS, AEAD, nonces, HKDF/HMAC, hashing, signatures, key exchange, randomness, constant-time, common misuse | Configuring TLS, encrypting data, deriving keys, signing, or auditing primitives |
| `./references/02-secrets-auth.md` | secrecy/zeroize, secret storage, password hashing (Argon2id), JWT validation, OAuth2/OIDC/PKCE, session/API-key design, key rotation, threat model | Handling secrets, implementing login/tokens, integrating OIDC, reviewing auth |

## Load Order

- TLS/primitives/randomness: `./references/01-tls-and-primitives.md`.
- Secrets/passwords/tokens/OIDC: `./references/02-secrets-auth.md`.
- Cross-cutting (threat model, rotation): both.
- Load only what the task needs.

## Review Workflow

1. State the threat model and what must be protected.
2. Choose vetted crates; do not compose primitives.
3. Fix key management: generation, storage, rotation, destruction.
4. Implement encryption/signing with unique nonces and constant-time checks.
5. Implement password and token flows with strict validation.
6. Ensure secrets are redacted and zeroized.
7. Test with known-answer vectors and misuse cases (bad tag, expired token, wrong `alg`).

## Port

- **Port id** — `skill://senior/rust-crypto` (version in `metadata.port-version`, currently `1.0.0`).
- **Kind** — read-only reference pack; no side effects, no tools required.
- **Entrypoint** — this `SKILL.md`; depth lives in `references/`.
- **Load modes** 1. `skill({ name: "rust-crypto" })`; Claude Code reads `<skills-dir>/rust-crypto/SKILL.md`. 2. Orchestrator: read `SKILL.md` then needed refs. 3. Not installed: degrade gracefully.
- **Consumer contract** — `metadata.consumers` lists allowed agents; reference as `load skill senior-rust-crypto (optional)`.
- **Stability** — `stable`; breaking changes bump `port-version` major.

## Contract

- References numbered `01`-`02`, consistent and cross-linked.
- Version claims are floors or "verify upstream"; never invent exact versions.
- Anti-patterns and checklists close every reference.
