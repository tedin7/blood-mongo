# Contributing to `blood-mongo`

Thank you for contributing! `blood-mongo` (`bson` + `mongo`) is an independent MIT-licensed pure-Blood workspace.

## Prerequisites

- Blood `0.0.28` (`blood --version`)
- Optional: local standalone MongoDB 7.0 if running `mongo/live_tests.blood`

See [JOIN.md](JOIN.md) for install commands and the 1-line coding-agent prompt.

## Development Workflow

1. Fork and create a branch from `main`.
2. Keep both `bson` and `mongo` pure Blood (zero C, zero FFI).
3. Add server-free unit or fault tests using `Db.Scripted` / scripted wire links so CI passes without `mongod`.
4. Run all checks:
   ```sh
   blood check --all-errors
   blood lint
   BLOOD_NO_VERDICT_CACHE=1 blood test
   ```
5. Open a pull request explaining the behavior change, error/retry semantics, and test coverage.

## Conventions

- **Fail loudly:** Never ignore unsupported URI options, truncated BSON frames, or mismatched wire replies.
- **Untrusted bytes:** Enforce `MAX_BYTES` / `MAX_DEPTH` and UTF-8 checks; return `bson.Error` instead of trapping.
- **Retry & unknown-outcome safety:** Preserve `Error.is_retryable` and `Error.is_outcome_unknown` invariants when modifying `link.blood`, `write.blood`, or `bulk.blood`.

## AI Assistance

AI-assisted contributions are welcome provided the author reviews the diff, confirms all checks pass, and documents any caveats clearly in the PR.
