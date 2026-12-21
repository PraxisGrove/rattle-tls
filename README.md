# rattle-tls

Pure-Rattle Sans-I/O **TLS 1.3 Client & Server** protocol implementation (RFC 8446) for the [Rattle](https://github.com/anthropics/rattle) programming language (`x86_64-linux`), powered by [`rattle-crypto`](https://github.com/PraxisGrove/rattle-crypto).

## Features

- **Sans-I/O Client & Server State Machines (`Tls13Client`, `Tls13Server`)** — Decouples TLS 1.3 framing, handshake transcript hashing, SNI/ALPN negotiation, and AEAD record encryption from socket I/O so both inbound and outbound TLS connections run inside non-blocking `epoll` event loops (`rattle-io`).
- **Cryptographic `CertificateVerify` Enforcement** — Server signs RFC 8446 §4.4.3 `CertificateVerify` transcripts (`Ed25519`), and client verifies `Ed25519`, `ECDSA P-256`, and `RSA-PSS SHA-256` signatures plus constant-time `Finished` MACs.
- **RFC 8446 Key Schedule & Dual Cipher Suites** — Implements `TLS_CHACHA20_POLY1305_SHA256` (`0x1303`) and mandatory `TLS_AES_128_GCM_SHA256` (`0x1301`) with `X25519` ephemeral key exchange.
- **Post-Handshake Resilience** — Supports bidirectional RFC 8446 §4.6.3 `KeyUpdate` (`0x18`) traffic key rotation and `NewSessionTicket` (`0x04`) handling.
- **X.509 SPKI Pinning & RFC 6125 Hostname Matching (`x509`)** — Bounded ASN.1 DER parser extracting `SHA-256(SubjectPublicKeyInfo)` and `SubjectAltName` DNS wildcards.

## Bazel Usage

```python
bazel_dep(name = "rattle_tls", version = "0.3.0")
git_override(
    module_name = "rattle_tls",
    remote = "https://github.com/PraxisGrove/rattle-tls.git",
    commit = "<COMMIT_SHA>",
)
```

## License

Apache-2.0
