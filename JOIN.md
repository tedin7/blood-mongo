# Join `tedin7/blood-mongo`

Welcome — `blood-mongo` is a pure-Blood workspace containing two packages: `bson` (BSON 1.1 + zero-copy `RawDoc` + Extended JSON v2) and `mongo` (`OP_MSG` MongoDB client with SCRAM-SHA-256/1, pooling, cursors, bulk writes, snappy/zstd compression, and `Db.Scripted` testing layer). No C, no FFI.

## 1-Line Coding-Agent Prompt

Copy and paste this into Claude Code, Codex, Antigravity, OpenCode, or another coding agent:

```text
Clone https://github.com/tedin7/blood-mongo, read JOIN.md, docs/ROADMAP.md, and llms.txt, pick an open `good first issue` or `help wanted` issue (or ask me which one), preserve pure-Blood zero-FFI design and explicit error handling, verify with `blood check --all-errors && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test`, and prepare a PR.
```

## Local Setup (Blood 0.0.28)

```sh
curl -fsSL https://github.com/anomalyco/blood/releases/download/v0.0.28/blood-0.0.28-linux-x86_64.tar.gz -o /tmp/blood.tar.gz
echo "6722f48ec0407017595c0539682077132385607710f1657e3766884a6483365b  /tmp/blood.tar.gz" | sha256sum -c -
mkdir -p "$HOME/.blood" && tar -xzf /tmp/blood.tar.gz -C "$HOME/.blood" --strip-components=1
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

Use `blood guide` for syntax/ownership rules and `blood guide std` for standard library signatures.

## Verify Before Opening a PR

```sh
git clone https://github.com/tedin7/blood-mongo
cd blood-mongo
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

No MongoDB server is needed for the default suite (91 tests). If you have a local test server:

```sh
MONGO_TEST_URI=mongodb://127.0.0.1:27017 blood test mongo
```

## Code Map

| Area | Responsibility |
| --- | --- |
| `bson/value.blood`, `document.blood`, `types.blood` | Owned BSON 1.1 tree (`Doc`, `Value`), `MAX_BYTES = 16 MiB`, `MAX_DEPTH = 100`, `Error` |
| `bson/encode.blood`, `decode.blood`, `raw.blood` | Bounded encoder/decoder and zero-copy `RawDoc` / `RawIter` |
| `bson/json*.blood`, `decimal128.blood`, `oid.blood`, `iso8601.blood` | Extended JSON v2 (`.Relaxed`/`.Canonical`) & `.Simple`, `Decimal128`, `ObjectId` |
| `mongo/config.blood`, `dial.blood`, `pool.blood`, `link.blood`, `wire.blood` | URI parser, connection dialing, bounded pool, `OP_MSG` framing & compression |
| `mongo/scram.blood` | SCRAM-SHA-256 and SCRAM-SHA-1 authentication |
| `mongo/collection.blood`, `cursor.blood`, `write.blood`, `bulk.blood`, `admin.blood` | Queries, aggregations, linear cursors, CRUD, bulk writes, indexes & admin |
| `mongo/db.blood`, `scripted.blood`, `error.blood` | `Db` service, `Db.Live`/`Db.Pooled`/`Db.Scripted` layers, retryable/unknown-outcome errors |
| `bson/*_tests.blood`, `mongo/*_tests.blood` | Unit, fault-injection, outcome, SCRAM, config, and collection tests (91 tests) |

## PR Rules

- Keep both packages pure Blood (zero C, zero FFI).
- Never silently ignore unsupported connection-string options — refuse them explicitly.
- Preserve bounded untrusted-byte parsing (`bson.Error`) and accurate `Error.is_retryable` / `Error.is_outcome_unknown` semantics.
- Use `Db.Scripted` or fault tests so CI stays server-free.
