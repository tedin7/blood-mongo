# AGENTS.md

This is a Blood workspace (`workspace.blood` with members `bson` and `mongo`).

- Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood map --sig` for exported package signatures.
- Run `blood check --all-errors`, `blood lint`, and `BLOOD_NO_VERDICT_CACHE=1 blood test` after edits (server-free unit/fault tests).
- Optional live tests: `MONGO_TEST_URI=mongodb://... blood test mongo` (uses `blood_mongo_tests` database and cleans up).
- Never bypass bounds checks in `bson` (`MAX_BYTES = 16 MiB`, `MAX_DEPTH = 100`), never silently ignore unsupported MongoDB URI options, and keep `bson` free of `unsafe` and FFI.
- Blood's cryptography is pre-alpha and unaudited; keep the no-TLS/private-network warning accurate.
