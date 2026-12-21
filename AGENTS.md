# AGENTS.md

**Status: installable (preview, 0.2.0).** `src/lib.fc` is the
implementation: FFI to the system libsqlite3 plus a safe layer. It is not
in the fastC prelude; a program gets it only through `fastc add`.

## Canonical idiom

```bash
fastc add https://github.com/fastc-lang/fastc-core-sqlite --name sqlite
fastc run                         # fastC >= 1.5; links sqlite3 via link_libs
```

```c
mod sqlite;
use sqlite::Db;
use sqlite::Stmt;
use sqlite::SqlError;

// open:   sqlite::open(addr(c.fs_read), addr(c.fs_write), addr(path))  -> res(Db, SqlError)
//         sqlite::open_memory()                                         -> res(Db, SqlError)
// write:  sqlite::exec(addr(db), cstr("CREATE TABLE ..."))              -> res(i64, SqlError)
// query:  prepare -> bind_* (index from 1) -> step until ok(false) -> column_* (col from 0) -> finalize
// close:  sqlite::close(addrm(db))
```

- Inspect every `res` with `if let ok(v) = r { ... }` / `if let err(e) = r { ... }`.
  `sqlite::last_message(addr(db))` gives the detailed error text.
- Call `column_*` only after `step` returned `ok(true)`, with
  `0 <= col < column_count`. Anything else is a contract violation and
  aborts the program.
- `column_text` and `column_blob` return copies the caller owns
  (`str::dispose`, `vec::release`).
- Values go through `?` placeholders and `bind_*`. Never build SQL text
  from input.

## Capabilities

- `open` needs `ref(CapFsRead)` and `ref(CapFsWrite)` from `caps::init()`
  in `main`. There is no read-only open.
- `open_memory` needs none: ATTACH and VACUUM INTO are disabled on every
  connection this package opens.

## What NOT to do

- Don't fabricate `Cap*` tokens: the compiler rejects them outside `mod caps`.
- Don't name the module `sqlite` and also write your own `extern "C"`
  declarations for `sqlite3_*`; use this package's API.
- Don't copy `Db` / `Stmt` values and use a copy after `close` /
  `finalize`; the contracts only see the copy you pass.
- Don't expect `ATTACH DATABASE` to work; it is refused on purpose.

## License

MIT.
