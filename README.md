# blood-mongo

A MongoDB client for [Blood](https://github.com/anomalyco/blood), written in Blood.

> [!WARNING]
> **Work in progress. There is no usable release yet.** The code lands here once it passes its tests against a real MongoDB server.
> Blood is pre-alpha, and its cryptography is unaudited. SCRAM authentication uses it.

This is an independent project. It is not part of Blood and is not made by the Blood team.

## Planned packages

| Package | What it does |
|---|---|
| `bson` | BSON types, bounded decoding of untrusted bytes, zero-copy reads of raw documents, and Extended JSON |
| `mongo` | `OP_MSG` client for MongoDB 7.0: SCRAM-SHA-256, connection pool, cursors, aggregation, and bulk writes |

## Scope

The first release targets a single `mongod`. Replica sets, sharding, transactions, and change streams are out of scope for now.

## License

[MIT](LICENSE)
