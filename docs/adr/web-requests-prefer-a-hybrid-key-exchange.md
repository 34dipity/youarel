---
status: proposed
date: 2027-01-02
---
# Web requests prefer a hybrid key exchange

## Context

Version 0.23.48 of `rustls` deprecates its `ring` provider, which has no post-quantum algorithm.
A page request reveals a link that a person keeps.
[Hybrid post-quantum cryptography](hybrid-post-quantum-cryptography.md) covers youarel's own protocols and leaves web requests open.

## Decision

Web requests and the release tasks use `aws-lc-rs`, the [default provider of `rustls`](https://github.com/rustls/rustls/blob/v/0.23.49/README.md#cryptography-providers).
It prefers X25519MLKEM768 and falls back to classical groups.

## Alternatives

Keeping `ring` leaves the build unchanged, but it blocks `rustls` updates and exposes recorded requests to a later quantum computer.
[Graviola](https://github.com/ctz/graviola#readme) has machine-checked arithmetic and needs no C compiler, but its authors still urge caution, and it requires AVX2 on Intel processors.
`rustls` lists no provider for libcrux and calls the one for RustCrypto experimental.

## Consequences

AWS-LC replaces `ring` in the command and the window launcher, and both grow.
Builds still need a C compiler.
A server without the hybrid group still gets a classical exchange.
Reconsider Graviola when its authors drop that caution.

## Confirmation

Tests require X25519MLKEM768 as the preferred group.
On macOS, Linux, and Windows, `youarel add` reads a page title over TLS.
