---
name: monolito
description: Use when working with `monolito` (tedin7/monolito), the pure-Blood MongoDB OP_MSG client (`mongo`) and BSON 1.1 library (`bson`) with zero C and zero FFI.
---

# monolito — Pure-Blood BSON 1.1 & MongoDB Client

`monolito` (`v0.1.0`) is a two-package pure-Blood workspace:
- `bson` (`bson/package.blood`): BSON 1.1 owned `Doc`/`Value`, zero-copy `RawDoc`, `ObjectId`, `Decimal128`, bounded encoding/decoding (`MAX_BYTES = 16 MiB`, `MAX_DEPTH = 100`), Extended JSON v2 & `.Simple`.
- `mongo` (`mongo/package.blood`): `OP_MSG` client over TCP for standalone `mongod` (MongoDB 7.0), SCRAM-SHA-256/1, `snappy`/`zstd`, connection pool, linear `Cursor`, bulk writes, and testable `Db` service (`Db.Live`, `Db.Pooled`, `Db.Scripted`).

## Install

```sh
blood pkg add github:tedin7/monolito@v0.1.0 --path bson --caps Clock,Random
blood pkg add github:tedin7/monolito@v0.1.0 --path mongo --caps Clock,Fs,Net,Random
```

> Note: Blood's cryptography is pre-alpha and unaudited; no TLS is implemented yet. Use on private networks only.

## Inspect Live Signatures

```sh
blood map --sig
```

## Key API

- **`bson`:** `Doc.new()`, `.with_field(k, v)`, `bson.encode(doc)?`, `bson.decode(bytes)?`, `bson.RawDoc.new(bytes)?`, `raw.find("k")?`, `raw.find_path("a.0.b")?`, `raw.validate()?`, `to_json(.Simple | .Relaxed | .Canonical)`, `parse_json`, `ObjectId.parse`, `Error { kind, at }`.
- **`mongo`:** `Config.from_uri(uri)?`, `provide { mongo.Db.Live(config) } { ... }`, `Db.Pooled(pool)`, `Db.Scripted`, `Pool.open/warm/stats/close`, `collection(name)`, `find`, `find_one`, `find_cursor`, `aggregate`, `insert_one/many`, `update_one/many`, `replace_one`, `delete_one/many`, `find_one_and_update`, `bulk_write`, `ping`, `run_command`, `create_indexes`, `list_indexes`, `drop`.
- **Linear Cursors:** always close with `c.collect()` or `c.close()`.

## Verification

1. `blood check --all-errors`
2. `BLOOD_NO_VERDICT_CACHE=1 blood test` (91 server-free tests)
3. `MONGO_TEST_URI=mongodb://... blood test mongo` (optional live server tests)
4. `blood lint`
