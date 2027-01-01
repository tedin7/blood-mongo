# blood-mongo

[![CI](https://github.com/tedin7/blood-mongo/actions/workflows/ci.yml/badge.svg)](https://github.com/tedin7/blood-mongo/actions/workflows/ci.yml)

[Roadmap](docs/ROADMAP.md) · [Join with an agent](JOIN.md) · [Contributing](CONTRIBUTING.md) · [llms.txt](llms.txt)

A MongoDB client for [Blood](https://github.com/anomalyco/blood), written in Blood. No C, no FFI.

> [!WARNING]
> Blood is pre-alpha, and its cryptography is unaudited. SCRAM authentication uses it, and there is no TLS here. Use it on a private network.

This is an independent project. It is not part of Blood and is not made by the Blood team. It was written with AI assistance.

| Package | What it does |
|---|---|
| [`bson`](bson/README.md) | BSON types, bounded decoding of untrusted bytes, zero-copy reads of raw documents, Extended JSON |
| [`mongo`](mongo/README.md) | `OP_MSG` client: SCRAM-SHA-256 and SCRAM-SHA-1, connection pool, cursors, aggregation, bulk writes, snappy and zstd |

## Install

Add `bson` first: `mongo` uses it, and Blood asks for each package's capabilities.

```sh
blood pkg add github:tedin7/blood-mongo@v0.1.0 --path bson --caps Clock,Random
blood pkg add github:tedin7/blood-mongo@v0.1.0 --path mongo --caps Clock,Fs,Net,Random
```

A whole program. Run it with `MONGO_URI` set and `blood run`:

```blood
namespace app

priv bundle System = {
    std.sys.Clock, std.sys.Dns, std.sys.Env, std.sys.Fs, std.sys.Net, std.sys.Poll, std.sys.Random, std.sys.Stdio,
}

priv fn run() needs { System, std.tasks.Tasks } fails { mongo.Error } {
    // mongodb://user:password@127.0.0.1:27017/shop?authSource=admin
    let config = mongo.Config.from_uri(std.sys.Env.var("MONGO_URI") ?? "")?
    provide { mongo.Db.Live(config) } {
        let books = mongo.collection("books")
        books.insert_one(bson.Doc.new().with_field("title", .String("Dune")).with_field("pages", .Int32(412)))?
        for book in books.find(bson.Doc.new())? { std.sys.Stdio.eprintln(book.to_json(.Simple)) }
    }
}

pub fn main() -> u8 needs { System } {
    provide { std.tasks.PoolTasks } {
        try {
            run()?
            0
        } catch {
            e => {
                std.sys.Stdio.eprintln("failed: $e")
                1
            }
        }
    }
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
