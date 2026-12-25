# valk-sqlite

Embedded SQLite for [Valk](https://valk-lang.dev) — one database file, no server, with WAL (Write-Ahead Logging) concurrency, prepared statements, backups, and full C-level performance.

**[Documentation](https://0xlorenz.github.io/valk-sqlite/) · [Core Guide](https://0xlorenz.github.io/valk-sqlite/guide.html) · [Advanced SQLite](https://0xlorenz.github.io/valk-sqlite/advanced.html) · [API Reference](docs/api.md)**

## Install & Requirements

Requires Valk `0.12.0`+ and system `libsqlite3` (`3.24`+):

- **Debian / Ubuntu:** `apt install libsqlite3-dev`
- **Fedora / RHEL:** `dnf install sqlite-devel`
- **Arch:** `pacman -S sqlite`
- **macOS:** included with Xcode Command Line Tools
- **Windows / cross-compile:** see [Prerequisites & Windows setup](https://0xlorenz.github.io/valk-sqlite/#install)

```sh
vman install github.com/0xlorenz/valk-sqlite
```

## Quick start

```rust
use sqlite

fn main() {
    // Opens a single-file database with WAL mode, foreign keys, and 5s busy timeout
    let db = sqlite.open_wal("app.db") ! panic("Cannot open: %{E.message}")
    defer db.close()

    db.exec("
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY,
            name TEXT NOT NULL,
            age INTEGER NOT NULL
        )
    ") ! panic("%{E.message}")

    // Parameterized write (values are bound, never interpolated into SQL)
    db.run("INSERT INTO users (name, age) VALUES (:name, :age)", .{
        "name" => "Ada"
        "age" => 36
    }) ! panic("%{E.message}")

    // Typed streaming query (no per-row map allocation)
    db.each_row("SELECT id, name, age FROM users WHERE age >= :min", fn(row: sqlite.Connection) bool !sqlite.Error {
        println("#" + row.col_int(0) + " " + row.col_string(1) + " (" + row.col_int(2) + ")")
        return true
    }, .{ "min" => 18 }) ! panic("%{E.message}")
}
```

## Key capabilities

- **Transactions, Savepoints & Concurrent Reads (WAL)** — Enables **WAL (Write-Ahead Logging)** by default so readers never block writers (and writes are faster), along with enforced foreign keys and a 5s busy timeout; includes `open_wal()` production settings, `transaction()` with `immediate` locking, composable savepoints via `with_transaction()`, and off-thread checkpoints via `wal_hook()` + `checkpoint()`.
- **Prepared Statements & Zero-Copy Fast Paths** — Automatic 64-entry LRU statement cache for `run()` / `select()` / `one()` / `value()`, reusable `Statement`s with positional `bind_text_bytes()` / `bind_blob_bytes()`, and `each_row()` / `next_row()` + `col_view()` for 0 B/row reads ([benchmarks](https://0xlorenz.github.io/valk-sqlite/guide.html#wal-performance)).
- **Custom SQL Functions, Backups & Incremental BLOB I/O** — Register Valk scalar functions, `Aggregate`s, sliding `WindowAggregate`s, and zero-copy `create_collation_bytes()`; run chunked online `backup_to()` / `backup_from()`, `vacuum_into()`, in-memory `serialize()` / `deserialize()`, and streaming `open_blob()` I/O.
- **Safety, Observability & Ecosystem Interop** — Thread-safe `InterruptHandle` query cancellation, `progress_handler()` deadlines, runtime `Limit` bounds, compile-time `set_authorizer()`, `trace()` / `profile()`, commit/update/rollback hooks, loadable extensions, drop-in [valk-sql](https://github.com/0xlorenz/valk-sql) adapter (`sqlite.database(con)` with `ColumnarRows`), and raw `sqlite3*` / `sqlite3_stmt*` handles.

> Commercial encryption (SEE / SQLCipher) and the SQLite session/changeset extension are not bound.

## Development

```sh
make deps        # Fetch valk-sql dependency into vendor/
make test        # Run the full test suite (override compiler: make vc=/path/to/valk test)
make lint        # Lint src/ with --deny-warnings
make example     # Build and run the included example
make docs        # Regenerate docs/api.md and docs/api-full.md
make site-serve  # Preview docs locally at http://localhost:8000
```

## License

[MIT](LICENSE).
