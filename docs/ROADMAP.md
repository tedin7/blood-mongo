# Roadmap — `blood-mongo`

## What it does today (`v0.1.0`)

`blood-mongo` is a zero-C, zero-FFI pure-Blood workspace with two packages (`bson` and `mongo`), tested under Blood `0.0.28` (`91` server-free unit/fault tests passing):

- **`bson` (`bson/README.md`):**
  - Full BSON 1.1 owned value tree (`Doc`, `Value`, `ObjectId`, `Decimal128`, `Binary`, `Regex`, `Timestamp`, `DateTime`, `MinKey`/`MaxKey`) with `MAX_BYTES = 16 MiB` and `MAX_DEPTH = 100`.
  - Zero-copy `RawDoc` / `RawIter` (`find`, `find_path`, `validate`, `to_doc`).
  - JSON conversion in `.Simple`, `.Relaxed`, and `.Canonical` (Extended JSON v2) forms plus `parse_json`.
  - Verified against PyMongo BSON fixtures and Node.js driver JSON output.
- **`mongo` (`mongo/README.md`):**
  - `OP_MSG` client over TCP for a standalone `mongod` (tested with MongoDB 7.0).
  - `SCRAM-SHA-256` and `SCRAM-SHA-1` auth, `snappy` and `zstd` wire compression, bounded connection pool (`Pool.open`, `warm`, `stats`, `close`).
  - Reads (`find`, `find_one`, `find_cursor`, `aggregate`, `aggregate_cursor`, `count_documents`, `estimated_document_count`, `distinct`), linear `Cursor`, writes (`insert_one`, `insert_many`, `update_one`, `update_many`, `replace_one`, `delete_one`, `delete_many`, `find_one_and_update`, `bulk_write`), and admin (`ping`, `run_command`, `list_collections`, `create_indexes`, `list_indexes`, `drop`).
  - Testable `Db` service with `Db.Live`, `Db.Pooled`, and `Db.Scripted` layers, plus explicit `Error.is_retryable`, `Error.is_outcome_unknown`, and `WriteFailure` reporting.

> Note: Blood's cryptography is pre-alpha and unaudited; no TLS is implemented yet. Use on private networks only.

## How we're expanding it

### Near-term

- **Indexed/map-backed lookup helper for large `bson.Doc`:** `Doc` lookups are currently linear (`O(n)`); add an optional indexed view or lookup benchmark so hot code paths stay fast on wide documents without sacrificing field order.
- **Borrowed UTF-8 string helper on `RawValue`:** Explore safe zero-copy string access or explicit validation helpers for `RawDoc` fields where callers want to avoid extra allocations.
- **Aggregation update pipelines & richer `Collection` helpers:** Add typed convenience wrappers for update-with-pipeline arrays (`update_one`/`update_many`/`find_one_and_update`) and `list_databases` / `coll_stats` admin helpers.

### Medium-term

- **Replica set / multi-host SDAM & `mongodb+srv://`:** Support seed lists, `hello` topology monitoring, primary discovery, and read preferences beyond a single standalone `mongod`.
- **Sessions & transactions:** Add logical session IDs (`lsid`), transaction numbers, and explicit `with_transaction` support once replica set/sharded topology support lands.
- **BSON `CodeWithScope` owned decoding:** Extend `bson.decode` to support JavaScript code with scope (currently readable via `RawDoc` only).

### Longer-term

- **TLS transport support:** Evaluate opt-in TLS (`tls=true`, CA verification, SNI) once Blood's `pkg/tls` reaches audited maturity.
- **Change streams & GridFS:** Add resumable `watch` cursors and chunked GridFS upload/download built on top of `Cursor` and `Collection`.
