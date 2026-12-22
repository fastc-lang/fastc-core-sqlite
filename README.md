# fastc-core-sqlite

[![CI](https://github.com/fastc-lang/fastc-core-sqlite/actions/workflows/ci.yml/badge.svg)](https://github.com/fastc-lang/fastc-core-sqlite/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/fastc-lang/fastc-core-sqlite?sort=semver)](https://github.com/fastc-lang/fastc-core-sqlite/releases) [![License](https://img.shields.io/github/license/fastc-lang/fastc-core-sqlite)](LICENSE)

> **Status: installable (preview, 0.2.0).** `src/lib.fc` is a real package: FFI bindings to the system libsqlite3 with a safe, contract-checked layer on top. Add it with `fastc add`; it is not part of the compiler prelude. CI builds and runs it against the latest fastC release and against fastC main (built from source) on every push and weekly. It has not been through the fastc-core audit cycle yet, and the API may change before 1.0.
>
> *Correction (2026-12-19): earlier versions of this README said the implementation shipped in the fastC v1.0 prelude. It did not; this package is the first implementation.*

## Requirements

- fastC 1.5 or later. The package marks its FFI wrappers
  `@panics(no_explicit)`, which fastC 1.4 and earlier cannot parse.
- libsqlite3 3.37 or later with its development files, at link time:
  - Debian / Ubuntu: `apt install libsqlite3-dev`
  - Fedora: `dnf install sqlite-devel`
  - Alpine: `apk add sqlite-dev`
  - macOS: ships with the system (`brew install sqlite` for a newer one)

## Install

```bash
fastc add https://github.com/fastc-lang/fastc-core-sqlite --name sqlite
```

`--name sqlite` sets the module name you import (`mod sqlite;`). Without
it the module is `mod fastc_core_sqlite;`.

The package declares `link_libs = ["sqlite3"]`, so fastC links libsqlite3
automatically. Passing `--cflags=-lsqlite3` as well, as the tests and CI
do, is harmless.

## Example

```c
mod sqlite;
use sqlite::Db;
use sqlite::Stmt;
use sqlite::SqlError;
use io::println;

fn main() -> i32 {
    let opened: res(Db, SqlError) = sqlite::open_memory();
    if let ok(db) = opened {
        discard(sqlite::exec(addr(db), cstr("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)")));
        let ins: res(Stmt, SqlError) = sqlite::prepare(addr(db), cstr("INSERT INTO users (name) VALUES (?)"));
        if let ok(s) = ins {
            let name: Str = str::from_cstr(cstr("ada"));
            discard(sqlite::bind_text(addrm(s), 1, addr(name)));
            if let err(e) = sqlite::step(addrm(s)) {
                println(sqlite::last_message(addr(db)));
            }
            str::dispose(addrm(name));
            sqlite::finalize(addrm(s));
        }
        sqlite::close(addrm(db));
        return 0;
    }
    return 1;
}
```

A complete program that inserts rows and reads them back is
[`examples/quickstart.fc`](examples/quickstart.fc).

## API

`Db`, `Stmt` and `SqlError` are structs; import them with `use sqlite::Db;`
and so on. Statements and databases are released explicitly (`finalize`,
`close`). Every fallible call returns `res(T, SqlError)`; inspect it with
`if let ok(v) = ...` / `if let err(e) = ...`.

| Function | Signature | Notes |
|---|---|---|
| `open` | `(ref(CapFsRead), ref(CapFsWrite), path: ref(Str)) -> res(Db, SqlError)` | Read-write, creates the file. Empty path or a NUL byte: SQLITE_CANTOPEN (14). |
| `open_memory` | `() -> res(Db, SqlError)` | Private in-memory database; no capability (see below). |
| `close` | `(mref(Db)) -> void` | Live statements keep the connection open until they are finalized. |
| `exec` | `(ref(Db), sql: raw(u8)) -> res(i64, SqlError)` | One or more `;`-separated statements; returns rows changed. |
| `prepare` | `(ref(Db), sql: raw(u8)) -> res(Stmt, SqlError)` | First statement only. |
| `bind_i64` / `bind_f64` / `bind_null` | `(mref(Stmt), index: i32, ...) -> res(bool, SqlError)` | Index from 1; past the last parameter: SQLITE_RANGE (25). |
| `bind_text` | `(mref(Stmt), index: i32, ref(Str)) -> res(bool, SqlError)` | SQLite copies the bytes. |
| `bind_blob` | `(mref(Stmt), index: i32, ref(Vec[u8])) -> res(bool, SqlError)` | SQLite copies the bytes; an empty vector is a zero-length blob, not NULL. |
| `step` | `(mref(Stmt)) -> res(bool, SqlError)` | `ok(true)`: a row is ready. `ok(false)`: done. |
| `reset` / `clear_bindings` | `(mref(Stmt))` | Rerun a statement / set its parameters to NULL. |
| `column_count` / `parameter_count` | `(ref(Stmt)) -> i32` | |
| `column_type` / `column_is_null` | `(ref(Stmt), col: i32) -> i32` / `bool` | 1 INTEGER, 2 FLOAT, 3 TEXT, 4 BLOB, 5 NULL. Columns from 0. |
| `column_i64` / `column_f64` | `(ref(Stmt), col: i32) -> i64` / `f64` | SQLite's conversion rules; NULL reads as 0. |
| `column_text` | `(ref(Stmt), col: i32) -> Str` | A copy you own (`str::dispose`). NULL reads as empty. |
| `column_blob` | `(ref(Stmt), col: i32) -> Vec[u8]` | A copy you own (`vec::release`). |
| `finalize` | `(mref(Stmt)) -> void` | |
| `changes` / `last_insert_rowid` | `(ref(Db)) -> i64` | |
| `error_code` / `primary_code` | `(SqlError) -> i32` | Extended code (2067) / primary code (19). |
| `error_message` | `(SqlError) -> raw(u8)` | Generic text, e.g. "constraint failed". |
| `last_message` | `(ref(Db)) -> raw(u8)` | Detailed text, e.g. "UNIQUE constraint failed: users.name". |

### Contracts

SQLite leaves several misuses undefined. Here they are `@requires`
contracts, checked at run time (in `--release` too), so a mistake stops
the program with `contract violated: ...` instead of reading garbage:

- reading a column when the last `step` did not return a row;
- a column index outside `0 .. column_count`;
- using a statement after `finalize`, or a database after `close`;
- a parameter index below 1.

[`tests/contracts`](tests/contracts) runs each of these and checks that
it aborts.

The handles are plain structs and the checks read the copy you pass: a
copy of a `Stmt` made before `finalize` still reads as live. Keep one copy
of each handle.

## Capabilities

- `open` takes `ref(CapFsRead)` and `ref(CapFsWrite)`. SQLite reads the
  database file and writes it and its rollback journal or WAL files.
  There is no read-only `open`: a read-only connection to a WAL database
  can still create the `-wal` and `-shm` files.
- `open_memory` takes no capability. That holds because every connection
  this package opens sets `SQLITE_LIMIT_ATTACHED` to 0, so SQL cannot
  reach other files through `ATTACH` or `VACUUM INTO` (both fail with
  "too many attached databases"; the tests check this). `open_memory`
  also sets `PRAGMA temp_store = MEMORY`; SQL that sets `temp_store` back
  to `FILE` can make SQLite spill large sorts to anonymous temporary
  files.
- `load_extension()` is off by default in SQLite and this package never
  turns it on.

`fastc add` shows the capabilities it finds in the package source
(`CapFsRead`, `CapFsWrite`, and `Caps` from the test programs) and the
library it links (`sqlite3`).

## SQL injection

SQL text is a C string (`cstr("...")`), meant for literals. Put values in
`?` placeholders and bind them with `bind_*`; never build SQL from input.

## Tests

```bash
cd tests/api && fastc run --cflags=-lsqlite3       # 49 checks; exit code = failures
cd tests/contracts && fastc run --cflags=-lsqlite3 -- column-before-step   # must abort
```

CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) installs the
latest fastC release (cosign-verified), and in a second job builds fastC
main from source so a compiler change that breaks this package shows up
before it ships. Each job checks that `src/lib.fc` has code,
type-checks and format-checks it, runs both test programs, and builds and
runs `examples/quickstart.fc` in a fresh project made with `fastc new` and
`fastc add`.

## Implementation notes

- Handles are `rawm(u8)` on the fastC side. No SQLite header is included;
  the `extern "C"` block in `src/lib.fc` is the binding.
- `bind_text` and `bind_blob` pass `SQLITE_TRANSIENT` (the integer -1) as
  the destructor, declared `isize` because fastC cannot make a function
  pointer from an integer. Every fastC target passes pointers and
  pointer-sized integers the same way.
- Connections report extended result codes.

## Releasing

1. Update `CHANGELOG.md`: move the `[Unreleased]` entries under a new `## [X.Y.Z] - YYYY-MM-DD` heading, and bump `version` in `fastc.toml`.
2. Tag and push: `git tag vX.Y.Z && git push origin vX.Y.Z`.
3. [`.github/workflows/release.yml`](.github/workflows/release.yml) creates the GitHub Release with that changelog section as its notes. It fails if the section is missing.

## License

MIT

## Part of fastC

[fastC](https://github.com/fastc-lang/fastC) is a systems language for verifiable AI-generated software: *specify once, generate freely, verify independently.* It compiles to portable C11. Contracts on public APIs are compiler obligations, and capabilities are typed arguments, so a signature shows what a function may do. See [www.fastc-lang.com](https://www.fastc-lang.com) and the [2.0 roadmap](https://github.com/fastc-lang/fastC/milestones).
