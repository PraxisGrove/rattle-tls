# rattle-tls

Pure-Rattle Sans-I/O **TLS 1.3** client protocol implementation (RFC 8446) for the [Rattle](https://github.com/anthropics/rattle) programming language (`x86_64-linux`), powered by [`rattle-crypto`](https://github.com/PraxisGrove/rattle-crypto).

## Features

- **Sans-I/O State Machine (`Tls13Client`)** — Decouples TLS framing, handshake transcript hashing, and AEAD record encryption from socket I/O so it integrates directly into non-blocking `epoll` loops (`rattle-io`).
- **RFC 8446 Key Schedule & Dual Cipher Suites** — Implements `TLS_CHACHA20_POLY1305_SHA256` (`0x1303`) and mandatory `TLS_AES_128_GCM_SHA256` (`0x1301`) with `X25519` ephemeral key exchange.
- **Post-Handshake Resilience** — Consumes post-handshake `NewSessionTicket` (`0x04`) records seamlessly and rotates traffic keys on `KeyUpdate` (`0x18`).
- **X.509 SPKI Pinning & RFC 6125 Hostname Matching (`x509`)** — Bounded ASN.1 DER parser extracting `SHA-256(SubjectPublicKeyInfo)` and `SubjectAltName` DNS wildcards.

## Bazel Usage

```python
bazel_dep(name = "rattle_tls", version = "0.1.0")
git_override(
    module_name = "rattle_tls",
    remote = "https://github.com/PraxisGrove/rattle-tls.git",
    commit = "<COMMIT_SHA>",
)
```

## License

Apache-2.0
