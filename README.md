# blood-mongo

A MongoDB client for [Blood](https://github.com/anomalyco/blood), written in Blood. No C, no FFI.

> [!WARNING]
> Blood is pre-alpha, and its cryptography is unaudited. SCRAM authentication uses it, and there is no TLS here. Use it on a private network.

This is an independent project. It is not part of Blood and is not made by the Blood team. It was written with AI assistance.

| Package | What it does |
|---|---|
| [`bson`](bson/README.md) | BSON types, bounded decoding of untrusted bytes, zero-copy reads of raw documents, Extended JSON |
| [`mongo`](mongo/README.md) | `OP_MSG` client: SCRAM-SHA-256 and SCRAM-SHA-1, connection pool, cursors, aggregation, bulk writes, snappy and zstd |

```blood
let config = mongo.Config.from_uri("mongodb://app:secret@127.0.0.1:27017/shop?authSource=admin")?
provide { mongo.Db.Live(config) } {
    let books = mongo.collection("books")
    books.insert_one(bson.Doc.new().with_field("title", .String("Dune")).with_field("pages", .Int32(412)))?
    for book in books.find(bson.Doc.new())? { println(book.to_json(.Simple)) }
}
```

## Scope

One standalone `mongod`, tested with MongoDB 7.0 on Linux x86_64 with Blood 0.0.19.

Not here: TLS, replica sets, sharding, transactions, change streams, GridFS. An option in the connection string that is not supported is refused, never ignored.

## Tests

```sh
blood test                                    # no server needed
MONGO_TEST_URI=mongodb://... blood test mongo  # also runs the live tests
```

The live tests use collections of their own in the database `blood_mongo_tests` and delete them afterwards.

## License

[MIT](LICENSE)
