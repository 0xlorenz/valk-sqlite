# valk-sqlite

Embedded SQLite for [Valk](https://valk-lang.dev) — zero-config single-file databases with prepared statements, transactions, backups, and high-performance streaming.

**[Documentation](https://0xlorenz.github.io/valk-sqlite/) · [Step-by-Step Guide](https://0xlorenz.github.io/valk-sqlite/tutorial.html) · [Recipes & Reference](https://0xlorenz.github.io/valk-sqlite/gallery.html) · [API Reference](docs/api.md)**

## Install

Requires Valk 0.12.0 or newer and SQLite 3.24+ on the system (`libsqlite3-dev` on Debian/Ubuntu, `sqlite-devel` on Fedora/RHEL, `sqlite` on Arch, preinstalled with Xcode CLT on macOS; see [Windows & cross-compile setup](https://0xlorenz.github.io/valk-sqlite/)).

```sh
vman install github.com/0xlorenz/valk-sqlite
```

## Quick start

```rust
use sqlite

fn main() {
    let db = sqlite.open("app.db") ! panic("Cannot open: %{E.message}")
    defer db.close()

    db.exec("CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT, age INTEGER)") ! panic("%{E.message}")

    // Write with bound parameters (never pasted into SQL)
    db.run("INSERT INTO users (name, age) VALUES (:name, :age)", .{
        "name" => "Ada"
        "age" => 36
    }) ! panic("%{E.message}")

    // Read rows
    let users = db.select("SELECT * FROM users WHERE age > :age", .{ "age" => 18 }) ! panic("%{E.message}")
    each users as user {
        println((user["name"] ?? sqlite.Value.null()).to_string())
    }

    // Read a single scalar value
    let count = (db.value("SELECT count(*) FROM users") ! panic("%{E.message}")).to_int()
    println("total users: " + count)
}
```

New to `valk-sqlite`? Follow the **[Step-by-Step Guide](https://0xlorenz.github.io/valk-sqlite/tutorial.html)**.

## Highlights

- **Prepared statements & zero-copy streaming** — Automatic 64-entry LRU statement cache, reusable `Statement`s, and `each_row()` / `next_row()` with `col_view()` for 0 B/row reads.
- **Safe defaults & nested transactions** — WAL mode, enforced foreign keys, and 5s busy timeout out of the box; `open_wal()` production preset, `transaction()`, and composable savepoints via `with_transaction()`.
- **Custom SQL written in Valk** — Register scalar functions, `Aggregate`s, sliding `WindowAggregate`s, zero-copy `create_collation_bytes()`, and native SQLite extensions.
- **Online backups, snapshots & BLOB streaming** — Chunked `backup_to()` / `backup_from()` with progress callbacks, `vacuum_into()`, `serialize()` / `deserialize()`, and incremental `open_blob()` I/O.
- **Production safety & observability** — Thread-safe `InterruptHandle` cancellation, `progress_handler()` deadlines, runtime DoS `Limit`s, compile-time `set_authorizer()`, `trace()`, `profile()`, and commit/update/rollback/WAL hooks.
- **Ecosystem interop** — Drop-in [valk-sql](https://github.com/0xlorenz/valk-sql) adapter (`sqlite.database(con)`) with zero-map `ColumnarRows`, plus raw `sqlite3*` / `sqlite3_stmt*` handles.

<details>
<summary><strong>Ergonomic vs. zero-copy APIs</strong></summary>

`valk-sqlite` offers both ergonomic map-based helpers and allocation-free streaming APIs (see [benchmarks](https://0xlorenz.github.io/valk-sqlite/gallery.html#zero-copy)):

| Task | Ergonomic API | Zero-Copy / Fast-Path API |
| :--- | :--- | :--- |
| Reading rows | `db.select()`, `db.one()`, `db.fetch_row(map)` | `db.each_row(...)`, `db.next_row()` + `col_int()` / `col_view()` / `col_bytes_into()` |
| Repeated queries | `db.run(sql, map)` (cached) | `db.prepare(sql)` + positional `stmt.bind_int()` / `bind_text_bytes()` / `bind_blob_bytes()` |
| Large BLOBs | `Value.of_blob(str)` | `stmt.bind_zeroblob()` + `db.open_blob()` (`read_into()`, `write_at()`) |
| Collations | `db.create_collation(name, fn)` | `db.create_collation_bytes(name, fn(a: local &[u8], b: local &[u8]) int)` |
| Snapshots | `db.serialize()` | `db.serialize_into(byte_buffer)` |
| `valk-sql` rows | `db.all()` (`Map[Value]`) | `sqlite.as_columnar(rows)` (`sql.ColumnarRows`) |

</details>

## Run the included example

```sh
make example
```

## Development

```sh
make deps        # Fetch valk-sql dependency into vendor/
make test        # Run the full test suite (override compiler: make vc=/path/to/valk test)
make lint        # Lint src/ with --deny-warnings
make example     # Build and run the included example
make docs        # Regenerate docs/api.md and docs/api-full.md
make site-serve  # Preview docs locally at http://localhost:8000
```

> Database encryption (SEE / SQLCipher) and the session/changeset extension are not bound.

## License

[MIT](LICENSE).
