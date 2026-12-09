# TLS, AEAD, KDFs, Signatures, and Randomness

Scope: rustls client/server configuration, providers and roots, ALPN/mTLS, AEAD nonces, HKDF/HMAC, hashing, Ed25519/X25519, CSPRNG, constant-time comparison, and the classic misuse patterns.

## rustls 0.23

```rust
use rustls::{ClientConfig, RootCertStore};
use std::sync::Arc;

let mut roots = RootCertStore::empty();
roots.extend(webpki_roots::TLS_SERVER_ROOTS.iter().cloned());

let config = ClientConfig::builder()
    .with_root_certificates(roots)
    .with_no_client_auth();
let connector = tokio_rustls::TlsConnector::from(Arc::new(config));
let stream = connector.connect(server_name, tcp).await?;
```

- `rustls` uses a **CryptoProvider**; set it once at startup (`aws_lc_rs::default_provider().install_default()`), or enable the `aws-lc-rs` (default) / `ring` feature.
- Trust: prefer `rustls-platform-verifier` (OS store, enterprise roots) or `webpki-roots`; never disable verification.
- Server name verification is mandatory; `ServerName::try_from("example.com")` (or an IP variant) — do not skip.
- ALPN: set `alpn_protocols` for HTTP/2 (`h2`, `http/1.1`) and gRPC.
- TLS versions: rustls 0.23 supports TLS 1.2/1.3; prefer 1.3, allow 1.2 for compatibility.
- mTLS: server requires client auth (`WebPkiClientVerifier`); client presents a cert/key (`with_client_auth_cert`).
- Session resumption is on by default in memory; for distributed servers, configure a shared session store if needed.
- Pin/verify only for controlled internal fleets; public TLS should use the platform verifier.

### Providers

| Provider | Notes |
|---|---|
| `aws-lc-rs` (default) | FIPS-capable builds, modern algorithms |
| `ring` | widely used, simpler build |
| custom | only with strong justification |

- A provider must be installed exactly once; two `install_default` calls error.
- FIPS: aws-lc-rs has a FIPS build; verify the exact feature/version upstream.

### Common TLS mistakes

- Accepting any certificate (`dangerous()` verifier) to "make it work".
- Using `webpki-roots` while behind a corporate MITM proxy (use platform verifier).
- Forgetting ALPN for gRPC (connection fails or falls back).
- Verifying a cert but not the hostname.
- Shipping a private key in the binary or repo.

## AEAD: AES-GCM / ChaCha20-Poly1305

```rust
use aes_gcm::{Aes256Gcm, KeyInit, aead::{Aead, OsRng, AeadCore}};

let key = Aes256Gcm::generate_key(&mut OsRng);
let cipher = Aes256Gcm::new(&key);
let nonce = Aes256Gcm::generate_nonce(&mut OsRng); // 96-bit
let ct = cipher.encrypt(&nonce, b"plaintext".as_ref())?;
let pt = cipher.decrypt(&nonce, ct.as_ref())?;
```

Rules:

- **Never reuse a (key, nonce).** With a random 96-bit nonce, the birthday bound limits the number of messages per key; rotate keys well before ~2^32 messages. For high volume, use XChaCha20-Poly1305 (192-bit random nonce) or a counter-based scheme.
- Store `nonce || ciphertext || tag` together; the tag is part of the ciphertext in the API.
- AEAD authenticates but does not bind context: include associated data (AAD) for version, tenant, record id to prevent swapping.
- Do not decrypt-then-validate; the AEAD tag is the integrity check.
- Distinguish `aes-gcm` (hardware AES, fast) from `chacha20poly1305` (fast without AES-NI; constant-time on all platforms).
- Never implement padding/oracle-prone schemes manually.

## Hashing

| Use | Algorithm |
|---|---|
| General integrity | SHA-256 / SHA-512 (`sha2` 0.11) |
| Password | Argon2id (never SHA) |
| Key derivation | HKDF-SHA256 |
| MAC | HMAC-SHA256 |
| Fast non-crypto hash | BLAKE3 (not for security) |
| Legacy compatibility | verify upstream guidance; avoid MD5/SHA-1 |

- Hash output is not a secret; a bare hash of a low-entropy secret (password) is crackable — use a KDF.
- Compare hashes/MACs in constant time (`subtle::ConstantTimeEq`).
- Domain-separate hashes with a prefix if the same hash is used for multiple purposes.

## HKDF

```rust
use hkdf::Hkdf;
use sha2::Sha256;

let hk = Hkdf::<Sha256>::new(Some(salt), ikm);
let mut okm = [0u8; 32];
hk.expand(b"myapp v1 aes key", &mut okm)?;
```

- HKDF extracts then expands; use distinct `info` strings per purpose/key.
- Never use raw ECDH output as a key; run it through HKDF.
- Salt can be public; keep it consistent per context.
- Do not exceed `255 * HashLen` output; derive separate keys instead.

## HMAC

- `Hmac<Sha256>::new_from_slice(key)` then `update`/`verify_slice` — `verify_slice` is constant-time.
- Use HMAC for webhook signatures, API request signing, and token integrity; include a timestamp and reject stale requests.
- Do not compare MACs with `==`.

## Signatures: Ed25519

```rust
use ed25519_dalek::{SigningKey, VerifyingKey, Signer, Verifier};
use rand::rngs::OsRng;

let signing = SigningKey::generate(&mut OsRng);
let verifying: VerifyingKey = (&signing).into();
let sig = signing.sign(b"message");
verifying.verify(b"message", &sig)?;
```

- Ed25519 signatures are deterministic; use them for authenticity, not encryption.
- Verify with the exact message bytes; domain-separate by prefixing a context string.
- Key generation from `OsRng`; never from a timestamp or low-entropy seed.
- For JWT, prefer EdDSA or ES256 via `jsonwebtoken`; keep the algorithm allow-list explicit.

## X25519 key exchange

- `x25519-dalek` for ECDH; hash the shared secret (HKDF) before use.
- Reject all-zero/low-order outputs where the API exposes `was_contributory`/`is_identity`.
- Ephemeral keys per session; authenticate the peer separately (TLS, signature).

## Randomness

| Need | Source |
|---|---|
| Keys, nonces, tokens | `OsRng` / `getrandom` |
| General randomness | `rand::rngs::SysRng` (or `OsRng`) |
| Reproducible tests | seeded `ChaCha` RNG **in tests only** |
| UUIDs | `uuid::Uuid::new_v4()` (CSPRNG-backed) |

- `thread_rng`/`SmallRng` are not for long-term keys.
- Never seed a CSPRNG with time/pid; never commit a seed.
- `getrandom` 0.4 is the low-level OS entropy source; use it in `no_std`/custom contexts.
- Entropy failures are fatal for security operations: propagate, do not fall back.

## Constant-time

- `subtle` provides `ConstantTimeEq`, `ConditionallySelectable`, `ConstantTimeGreater`.
- Use for: MAC/tag comparison, token lookup, PIN checks, signature verification glue.
- Do not branch on secret data; avoid early returns that leak length/content.
- Length itself can leak; pad or hash to fixed size when it matters.

## Key management

- Generate with `OsRng`; store in a KMS/secret manager or OS keychain, not in source/config.
- Rotate on a schedule and on compromise; version keys (`kid`) so old data remains decryptable.
- Encrypt data keys with a master key (envelope encryption) to limit blast radius.
- Zeroize in-memory keys (`Zeroizing<Vec<u8>>`); `mlock` if the platform allows and the threat model needs it.
- Backups of keys are as sensitive as the keys; restrict and audit access.

## Anti-Patterns

- Disabling certificate/hostname verification.
- Reusing nonces, or using a counter without persistence.
- `==` on MACs/tokens/password hashes.
- Raw SHA for passwords.
- Using ECDH output directly as an encryption key.
- Seeding RNG with time; `thread_rng` for long-term keys.
- Logging keys, nonces, plaintexts, or tokens.
- Hand-rolled padding/oracle schemes.
- One global key for all tenants/data.

## Checklist

- [ ] Vetted crates only; no hand-rolled crypto.
- [ ] One `CryptoProvider` installed; TLS verification and hostname checks on.
- [ ] TLS via platform verifier or maintained roots; ALPN set.
- [ ] AEAD nonces unique; key rotation bound documented; AAD used for context.
- [ ] Passwords use Argon2id; MAC/hash comparisons constant-time.
- [ ] KDF (HKDF) applied to ECDH and to derive purpose-specific keys.
- [ ] CSPRNG (`OsRng`/`getrandom`) for all secrets.
- [ ] Keys stored in a secret manager and rotated; `kid` versioning.
- [ ] Secrets zeroized and never logged.
