# Changelog

All notable changes to `monolito` are documented in this file.

## [0.1.0] - 2026

### Added
- `bson` package: BSON 1.1 owned value tree (`Doc`, `Value`, `ObjectId`, `Decimal128`, `Binary`, `Regex`, `Timestamp`, `DateTime`, `MinKey`/`MaxKey`), zero-copy `RawDoc` / `RawIter`, bounded encoding/decoding (`MAX_BYTES = 16 MiB`, `MAX_DEPTH = 100`), and JSON conversion (`.Simple`, `.Relaxed`, `.Canonical` + `parse_json`).
- `mongo` package: pure-Blood `OP_MSG` client over TCP for standalone `mongod` (tested on MongoDB 7.0), SCRAM-SHA-256 and SCRAM-SHA-1 auth, snappy and zstd wire compression, bounded connection pool, linear `Cursor`, aggregation, bulk writes, admin helpers, and testable `Db` service (`Db.Live`, `Db.Pooled`, `Db.Scripted`).
- `91` server-free unit/fault tests, CI workflow, `JOIN.md`, `docs/ROADMAP.md`, `CONTRIBUTING.md`, and `llms.txt`.
