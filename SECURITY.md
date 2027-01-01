# Security Policy

## Reporting a Vulnerability

Please report vulnerabilities privately via GitHub Security Advisories:

https://github.com/tedin7/monolito/security/advisories/new

Include a minimal reproducer (BSON hex bytes, JSON input, or URI/command sequence) and your Blood toolchain version.

## Important Cryptography & Transport Notice

- Blood is pre-alpha and its `std.crypto` implementation is unaudited.
- `mongo` does **not** implement TLS; SCRAM-SHA-256 / SCRAM-SHA-1 authentication runs over plain TCP. Deploy **only on trusted private networks**.
- `bson` enforces strict bounds on untrusted input (`MAX_BYTES = 16 MiB`, `MAX_DEPTH = 100`), validates UTF-8 strings, and uses zero `unsafe` and zero FFI.
- Highest-priority reports: parser crashes/out-of-bounds reads in `bson`, SCRAM/wire framing bypasses, or unhandled unbounded allocations.
