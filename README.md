<p align="center">
  <a href="https://tedin7.github.io/monolito/">
    <img src="site/headline.png" alt="monolito — Zero-C MongoDB client & BSON 1.1 library for Blood" width="838">
  </a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/monolito/">Live Demo</a> ·
  <a href="bson/README.md">bson docs</a> ·
  <a href="mongo/README.md">mongo docs</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="JOIN.md">Join with an agent</a> ·
  <a href="skills/monolito/SKILL.md">Agent Skill</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

<p align="center">
  <a href="https://github.com/tedin7/monolito/actions/workflows/ci.yml"><img src="https://github.com/tedin7/monolito/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/monolito/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="monolito live demo preview">
    </picture>
  </a>
</p>

A MongoDB client and BSON 1.1 library for [Blood](https://github.com/anomalyco/blood), written in pure Blood. No C, no FFI.

> [!WARNING]
> Blood is pre-alpha, and its cryptography is unaudited. SCRAM authentication uses it, and there is no TLS here. Use it on a private network.

This is an independent project. It is not part of Blood and is not made by the Blood team. It was written with AI assistance.

| Package | What it does |
| --- | --- |
| [`bson`](bson/README.md) | BSON 1.1 types, bounded decoding (`MAX_BYTES = 16 MiB`, `MAX_DEPTH = 100`), zero-copy `RawDoc`, Extended JSON v2 |
| [`mongo`](mongo/README.md) | `OP_MSG` client: SCRAM-SHA-256 and SCRAM-SHA-1, connection pool, linear cursors, aggregation, bulk writes, snappy and zstd |

## Install

Add `bson` first: `mongo` uses it, and Blood asks for each package's capabilities.

```sh
blood pkg add github:tedin7/monolito@v0.1.0 --path bson --caps Clock,Random
blood pkg add github:tedin7/monolito@v0.1.0 --path mongo --caps Clock,Fs,Net,Random
```

Use with a coding agent:

```sh
npx skills add tedin7/monolito
```

## Quickstart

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
```

## You need | You write

| You need | You write |
| --- | --- |
| Encode a BSON 1.1 document | `let bytes = bson.encode(bson.Doc.new().with_field("title", .String("Dune")))?` |
| Zero-copy field lookup | `let raw = bson.RawDoc.new(bytes)?; let v = raw.find("title")?` |
| Extended JSON v2 output | `let json = raw.to_json(.Canonical)?` *(or `.Relaxed` / `.Simple`)* |
| Connect via `OP_MSG` | `let cfg = mongo.Config.from_uri(uri)?; provide { mongo.Db.Live(cfg) } { ... }` |
| Query with linear cursor | `let mut c = books.find_cursor(filter)?; let rows = c.collect()?` |
| Test without a server | `provide { mongo.Db.Scripted } { ... }` |

## Scope

One standalone `mongod`, tested with MongoDB 7.0 on Linux x86_64 (originally on Blood 0.0.19; server-free tests verified on Blood 0.0.28).

Not here: TLS, replica sets, sharding, transactions, change streams, GridFS. An option in the connection string that is not supported is refused, never ignored.

## Tests

```sh
blood test                                    # 91 server-free tests
MONGO_TEST_URI=mongodb://... blood test mongo  # also runs live tests
```

The live tests use collections of their own in `blood_mongo_tests` and delete them afterwards.

## Help build it

Paste this into your coding agent to pick up an [open issue](https://github.com/tedin7/monolito/issues):

```text
Clone https://github.com/tedin7/monolito, read AGENTS.md, JOIN.md, and docs/ROADMAP.md, pick one open issue, implement it keeping zero C/FFI and strict bounds, verify with `blood check --all-errors`, `blood lint`, and `BLOOD_NO_VERDICT_CACHE=1 blood test`, and open a focused PR.
```

See [SECURITY.md](SECURITY.md), [CHANGELOG.md](CHANGELOG.md), and [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
