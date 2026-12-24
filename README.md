
# valk-sqlite

A SQLite client for [Valk](https://valk-lang.dev). It binds the SQLite C library, so the
database runs inside your program: no server, no port, no credentials, one file.

Requires Valk 0.10.0 or newer, and SQLite 3.24 or newer on the system:

| system | install |
| --- | --- |
| Debian, Ubuntu | `apt install libsqlite3-dev` |
| Fedora, RHEL | `dnf install sqlite-devel` |
| Arch | `pacman -S sqlite` |
| macOS | already there, with the Command Line Tools |
| Windows | `sqlite3.dll` next to the program, and `sqlite3.lib` to link against |

On Windows, SQLite ships a DLL but no import library. Make one from the `.def` in the same
download and point the build at it:

```sh
curl -O https://www.sqlite.org/2025/sqlite-dll-win-x64-3500400.zip
unzip sqlite-dll-win-x64-3500400.zip            # sqlite3.dll and sqlite3.def
(echo "LIBRARY sqlite3.dll"; cat sqlite3.def) > sqlite3-named.def
llvm-dlltool -m i386:x86-64 -d sqlite3-named.def -l sqlite3.lib

valk build ./src --target win-x64 -L .          # finds sqlite3.lib here
```

`sqlite3.dll` then has to sit next to the program when it runs. Cross-compiling for macOS from
another system needs `libsqlite3.tbd` from the macOS SDK in a `-L` directory the same way;
building on macOS itself needs nothing.

## Install

```
vman install github.com/0xlorenz/valk-sqlite
```

## Example

```rust
use sqlite

let db = sqlite.open("app.db") ! panic("Cannot open: %{E.message}")
defer db.close()

db.exec("CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT, age INTEGER)") ! panic("%{E.message}")

// Write. Values are bound, never pasted into the SQL
db.run("INSERT INTO users (name, age) VALUES (:name, :age)", .{ "name" => "Ada", "age" => 36 }) ! panic("%{E.message}")
println("wrote row " + db.last_insert_id)

// Read every row
let users = db.select("SELECT * FROM users WHERE age > :age", .{ "age" => 18 }) ! panic("%{E.message}")
each users as user {
    println((user["name"] ?? sqlite.Value.null()).to_string())
}

// Read one value
let count = (db.value("SELECT count(*) FROM users") ! panic("%{E.message}")).to_int()
```

`run` returns the number of rows it changed, `select` returns every row, `one` returns the first
row (or `null`), and `value` returns the first column of the first row. For zero-allocation
streaming over large results, `each_row` calls a `local fn` per row and finishes automatically, or
`query` with `fetch_row` / `next_row` gives manual control:

```rust
db.each_row("SELECT id, name FROM users ORDER BY id", fn(row: sqlite.Connection) bool !sqlite.Error {
    println(row.col_int(0) + ": " + row.col_string(1))
    return true
}) ! panic("%{E.message}")
```

The same map is filled again for every row. Without a map at all, `next_row` moves to the next
row and the `col_*` methods read its columns by index, from 0:

```rust
db.query("SELECT id, name, email FROM users ORDER BY id") ! panic("%{E.message}")
while db.next_row() ! panic("%{E.message}") {
    let id = db.col_int(0)
    let name = db.col_string(1)                 // a new string
    let email = db.col_string_or_null(2)        // null for NULL
    let bytes = db.col_view(1)                  // no allocation; valid until the next row
}
```

There are `col_int`, `col_uint`, `col_float`, `col_bool`, `col_string`, their `_or_null` versions,
`col_view` (direct zero-copy slice for text and blobs; multiple views from the same row stay valid
together until the next row), `col_bytes` (byte length without copying), `col_bytes_into` (appends
into a reusable `ByteBuffer`), `col_value`, `col_type` and `col_is_null`; `col_count`, `col_name`,
`col_index` and `col_decltype` describe the columns.

A query that is read to the end lets go of its statement by itself. To stop early, such as
after the first row, call `finish`; otherwise the statement keeps its read lock, which in WAL
mode holds back checkpoints, until the next query on the connection starts:

```rust
db.query("SELECT id FROM users WHERE email = :email", .{ "email" => email }) ! panic("%{E.message}")
let id = (db.next_row() ! panic("%{E.message}")) ? db.col_int(0) : 0
db.finish()
```

## Values

A row is a `Map[sqlite.Value]`. SQLite stores what it is given rather than what a column
declares, so `Value.type` says what came back and the `to_*` methods convert:

```rust
value.is_null()             // the column was NULL
value.to_string()           // the bytes; numbers are formatted
value.to_string_or_null()   // null for NULL, to tell it apart from an empty string
value.as_bytes()            // zero-copy &[u8] view for text and blobs
value.to_int()              // text is parsed, floats are truncated (also to_int_or_null)
value.to_uint()             // negative values become 0 (also to_uint_or_null)
value.to_float()            // also to_float_or_null
value.to_bool()             // 1 and 0, or true/false/yes/on/t (case-insensitive; also to_bool_or_null)
value.to_json()             // parsed as JSON
value.is_blob()
```

Binding goes the other way by itself: integers, floats, bools, text, `json.Value` and their
nullable versions all convert. Blobs are explicit, since text and bytes are both a `String`
(use `Value.of_blob_bytes` when starting from a `&[u8]` slice):

```rust
db.run("INSERT INTO files (name, data) VALUES (:name, :data)", .{
    "name" => "logo.png"
    "data" => sqlite.Value.of_blob(bytes)
}) ! panic("%{E.message}")
```

Text and blobs keep every byte, zero bytes included.

## Placeholders

SQLite understands `:name`, `@name`, `$name` and `?`, and all of them work here. Values come
from the map passed to the query, or from `bind` and `bindv` beforehand:

```rust
db.run("UPDATE users SET name = :name WHERE id = :id", .{ "name" => "Ada", "id" => 1 }) ! panic("%{E.message}")

db.bind("tenant", tenant_id)      // stays bound until the next query runs
db.bindv("first ?")               // fills the next `?`
```

A name the statement does not use is ignored, so a setting every query shares can be bound
once. There is no list expansion: a `IN (...)` needs one placeholder per value, and
`sqlite.placeholders(n)` writes them.

## Transactions

`transaction` commits when the closure succeeds and rolls back automatically on any thrown error:

```rust
db.transaction(fn() !sqlite.Error {
    db.run("UPDATE accounts SET balance = balance - 10 WHERE id = 1") !>
    db.run("UPDATE accounts SET balance = balance + 10 WHERE id = 2") !>
}, true) ! panic("%{E.message}")
```

`with_transaction(body, mode)` supports `TransactionMode.deferred`, `TransactionMode.immediate`,
and `TransactionMode.exclusive` and automatically uses nested savepoints when called inside an
active transaction. `begin`, `begin_with`, `commit`, `rollback`, `txn_state`, `with_savepoint`,
`savepoint`, `rollback_to` and `release` are also available for manual control. Passing
`immediate: true` takes the write lock at once, which is what a transaction that reads a value and
then writes it back needs: without it two such transactions can both read, and the second one to
write is thrown out with `busy`.

Many writes belong in one transaction. SQLite commits each statement on its own otherwise,
which means a disk flush per row.

## Opening

```rust
let db = sqlite.open("app.db", .{
    read_only: false                    // writing then throws `readonly`
    create: true                        // create the file when it does not exist
    busy_timeout_ms: 5000               // how long to wait for another connection before `busy`
    foreign_keys: true                  // enforced; SQLite itself leaves them off
    journal: sqlite.Journal.wal         // readers and one writer at the same time
    synchronous: sqlite.Synchronous.normal // standard WAL companion; default is `keep`
}) ! panic("%{E.message}")

let db = sqlite.open_wal("app.db") ! panic("%{E.message}") // WAL + NORMAL sync + 64 MiB cache + MEMORY temp_store + mmap
let memory = sqlite.open_memory() ! panic("%{E.message}")   // gone when the connection closes
```

The defaults are what a program that serves requests wants: WAL, foreign keys on, and a wait
rather than an immediate `busy`. `OpenOptions` also supports `shared_cache`, `memory`, `nofollow`,
`cache_size`, `temp_store`, and `mmap_size` (or apply them later with `db.configure_pragmas`).
`journal` and `synchronous` are left alone for in-memory databases (including URI databases with
`mode=memory`) and read-only connections.

`db.set_busy_timeout(ms)`, `db.changes()`, `db.total_changes()`, `db.db_filename()`,
`db.table_column_metadata(table, col)`, `db.release_memory()`, `db.get_pragma(name)`,
`db.set_pragma(name, value)`, `sqlite.has_fts5()`, `sqlite.has_json()`, and
`sqlite.has_compile_option(name)` inspect or adjust an open connection.

## Cancellation, timeouts, and limits

To cancel a running query safely from another thread, obtain an atomic `InterruptHandle` before
handing it across threads (it synchronizes with `db.close()` so concurrent close and interrupt are
always memory-safe):

```rust
let cancel: atomic sqlite.InterruptHandle = db.interrupt_handle()
// From another thread:
cancel.interrupt()   // running query throws Error.interrupted
```

On the same thread, `progress_handler` checks a callback every N virtual-machine steps (useful for
per-query deadlines), and `set_limit` / `get_limit` enforce SQLite run-time DoS limits
(`Limit.sql_length`, `Limit.length`, `Limit.expr_depth`, `Limit.variable_number`, etc.):

```rust
db.set_limit(sqlite.Limit.sql_length, 65536) ! panic("%{E.message}")
db.set_limit(sqlite.Limit.expr_depth, 100) ! panic("%{E.message}")

let deadline = time.mono_ms() + 100
db.progress_handler(1000, fn() bool {
    return time.mono_ms() >= deadline
}) ! panic("%{E.message}")
```

## Threads and coroutines

SQLite runs in your program, so a query does its work on the calling thread and blocks it,
other coroutines included, until it is done. A connection belongs to one thread: give every
thread its own, as in

```rust
global db: sqlite.Connection (sqlite.open("app.db") !! )
```

which every thread runs for itself. Several connections to one file work together through the
database's own locking; that is what `busy_timeout_ms` and WAL are for.

## Functions written in Valk

SQL can call a Valk closure, which is how a rule that is easier to write in Valk than in SQL
gets used inside a query:

```rust
db.create_function("slugify", 1, fn(args: Array[sqlite.Value]) sqlite.Value !sqlite.Error {
    let text = (args.get(0) !? sqlite.Value.null()).to_string()
    return sqlite.Value.of(text.lower().replace(" ", "-"))
}, true) ! panic("%{E.message}")

let slug = db.value("SELECT slugify(title) FROM posts WHERE id = :id", .{ "id" => 1 }) ! panic("%{E.message}")
```

`arg_count` is how many arguments the function takes, or -1 for any number. `deterministic`
says the same arguments always give the same answer, which lets SQLite use it in an index, as in
`CREATE INDEX posts_slug ON posts (slugify(title))`. Leave it off for anything that reads a clock
or a counter. Pass `direct_only: true` to restrict the function to top-level SQL (`SQLITE_DIRECTONLY`,
blocking it inside triggers, views, and `CHECK` constraints). `remove_function` and
`remove_aggregate` unregister them and release their callbacks immediately.

An error the handler throws becomes the error of the query. The handler runs while the query
runs, on the same thread, so it may not use the connection it was registered on.

An aggregate works over the rows of a group. `create_aggregate` takes a function that makes the
object collecting one aggregation: `step` gets every row and `finish` returns the answer.

```rust
class Median is sqlite.Aggregate {
    values: Array[float] (.{})
    + fn step(args: Array[sqlite.Value]) !sqlite.Error {
        this.values.append((args.get(0) !? sqlite.Value.null()).to_float())
    }
    + fn finish() sqlite.Value !sqlite.Error {
        if this.values.length == 0 : return sqlite.Value.null()
        this.values.sort()
        return sqlite.Value.of_float(this.values.get(this.values.length / 2) !? 0)
    }
}

db.create_aggregate("median", 1, fn() sqlite.Aggregate { return Median {} }, true) ! panic("%{E.message}")
let per_team = db.select("SELECT team, median(score) FROM results GROUP BY team") ! panic("%{E.message}")
```

Every group gets an object of its own, so `GROUP BY` works as it does for `sum` or `count`.
SQL window functions (`OVER (...)`) are registered the same way via `create_window_function` (using
the `WindowAggregate` interface with `step`, `inverse`, `value`, and `finish`) and removed with
`remove_window_function`.

A collation is an ordering of text, used by `COLLATE`, by a comparison and by an index:

```rust
db.create_collation("caseless", fn(left: String, right: String) int {
    let a = left.lower()
    let b = right.lower()
    if a == b : return 0
    return a < b ? -1 : 1
}) ! panic("%{E.message}")

db.query("SELECT name FROM users ORDER BY name COLLATE caseless") ! panic("%{E.message}")
```

Unlike SQLite's own `NOCASE`, which only folds ASCII, this one folds whatever `String.lower`
does. For large sorts or indexes where allocating two `String`s per comparison is too expensive,
use `create_collation_bytes(name, fn(a: local &[u8], b: local &[u8]) int)` for zero-copy
comparisons, and `remove_collation(name)` to unregister one. A collation has to be consistent:
equal arguments always 0, and the same pair always the same answer, or the ordering of a query
becomes unpredictable.

## Backups

```rust
db.backup_to("backup.db") ! panic("%{E.message}")

// Chunked backup with progress reporting
db.backup_to("backup.db", .{
    pages_per_step: 100
    sleep_ms: 25
    on_progress: fn(remaining: uint, total: uint) {
        println("copied " + (total - remaining) + "/" + total + " pages")
    }
}) ! panic("%{E.message}")

// Restore a backup or load a file database into :memory:
let mem = sqlite.open_memory() ! panic("%{E.message}")
mem.backup_from("backup.db") ! panic("%{E.message}")

// Copy directly between two open connections, compact with VACUUM INTO, or snapshot as bytes:
db.backup_to_connection(mem) ! panic("%{E.message}")
db.vacuum_into("compact.db") ! panic("%{E.message}")
let bytes = mem.serialize() ! panic("%{E.message}")
let clone = sqlite.open_memory() ! panic("%{E.message}")
clone.deserialize(bytes) ! panic("%{E.message}")
```

This is SQLite's online backup: pages are stepped in chunks with automatic retry on `busy`/`locked`
so other connections can keep writing. Copying the file with `fs.copy` cannot, and can give a
damaged copy.

## Hooks, tracing, and extensions

- `db.update_hook(fn(op, db_name, table, rowid) { ... })` fires on row inserts, updates, and deletes.
- `db.commit_hook(fn() bool { ... })` fires before commit (returning `false` rolls back with `Error.constraint`).
- `db.rollback_hook(fn() { ... })` fires on every transaction rollback.
- `db.set_authorizer(fn(action, arg1, arg2, db_name, trigger) sqlite.AuthDecision { ... })` enforces
  compile-time SQL policies (`allow`, `deny`, `ignore`) and invalidates the statement cache automatically.
- `db.trace(fn(sql) { ... })` and `db.profile(fn(sql, elapsed_ns) { ... })` observe expanded SQL and
  execution timings (both can be active at the same time).
- `db.enable_load_extension(true)` and `db.load_extension(path)` load native SQLite extensions (disabled by default).

## Streaming BLOB I/O

For large blobs that should not be loaded into memory all at once, `open_blob` wraps SQLite's
incremental BLOB I/O (`sqlite3_blob_open`):

```rust
db.run("INSERT INTO files (data) VALUES (zeroblob(:n))", .{ "n" => 1024 * 1024 }) ! panic("%{E.message}")
let blob = db.open_blob("files", "data", db.last_insert_id, true) ! panic("%{E.message}")
defer blob.close()

blob.write_at(0, chunk) ! panic("%{E.message}")
let n = blob.read_into(0, buf.view()) ! panic("%{E.message}")
```

`Blob.read(offset, length)` reads a slice into a new `String`, `Blob.reopen(rowid)` retargets the
handle to another row without reopening, and `Blob.read_all()` reads the whole blob. Use
`Statement.bind_zeroblob(index, size)` to preallocate zero-filled blobs without allocating in Valk.

## WAL checkpoints

In WAL mode a commit goes to the `-wal` file, and a checkpoint copies it back into the
database. SQLite does that inside the commit that takes the WAL past 1000 pages, so that one
commit waits for it. A program that writes a lot can turn that off on its writers and
checkpoint from a connection of its own on another thread:

```rust
// The writer: no checkpoints in its commits, a signal when the WAL grows
let db = sqlite.open("app.db", .{ wal_autocheckpoint: 0 }) ! panic("%{E.message}")
db.wal_hook(fn(pages: uint) {
    if pages > 4000 : checkpoint_needed.send(true)  // e.g. a sync.Channel
}) ! panic("%{E.message}")

// The checkpoint thread, with its own connection
let result = checkpointer.checkpoint(sqlite.Checkpoint.passive) ! panic("%{E.message}")
```

`checkpoint` takes `passive` (the default; never waits), `full`, `restart` or `truncate` (also
empties the `-wal` file), plus an optional `db_name` for an attached database, and returns the
pages in the WAL, the pages copied and whether it gave up waiting (`busy`). The hook runs inside
every commit, on the thread of the connection, and may not use the connection. Setting a hook turns
the automatic checkpoint off; `set_wal_autocheckpoint(pages)` sets it again, replacing the hook.

## Raw handles

`db.handle()` and `statement.handle()` return the `sqlite3*` and `sqlite3_stmt*`, for a SQLite
function this package does not bind. They are unsafe: invalid once closed, and a statement
stepped or reset behind the package's back confuses the connection.

```rust
extern fn sqlite3_db_filename(db: ptr, name: cstring) ?cstring;

@unsafe
let file = sqlite3_db_filename(db.handle(), "main".data_cstring)
```

## Errors

Every method throws `sqlite.Error`, a tagged union whose variants carry `(message, result_code, sql)` with `E.message`, `E.result_code`, `E.sql`, and `E.to_string()` getters. `result_code` holds SQLite's own result code, extended where SQLite has one, and `sql` the statement that failed:

| variant | when |
| --- | --- |
| `.open` | the file could not be opened or created |
| `.syntax` | the SQL could not be prepared: a typo, an unknown table or column |
| `.constraint` | a `UNIQUE`, `NOT NULL`, `CHECK` or foreign key rule was broken |
| `.busy` | another connection held the database for longer than the busy timeout |
| `.readonly` | the database is read-only |
| `.corrupt` | the file is not a database, or it is damaged |
| `.interrupted` | `interrupt` was called from another thread while the query ran |
| `.error` | any other answer from SQLite |
| `.closed` | the connection is closed |

```rust
db.run("INSERT INTO users (email) VALUES (:email)", .{ "email" => email }) ! {
    if E is .constraint : return "that email is already taken"
    throw E
}
```

## Prepared statements

A statement that runs many times can be prepared once and then run with other values each time,
which skips the parsing and the lookup of the SQL:

```rust
let insert = db.prepare("INSERT INTO users (name, age) VALUES (:name, :age)") ! panic("%{E.message}")
defer insert.close()
each people as person {
    insert.run(.{ "name" => person.name, "age" => person.age }) ! panic("%{E.message}")
}

let find = db.prepare("SELECT * FROM users WHERE age > :age") ! panic("%{E.message}")
let adults = find.select(.{ "age" => 18 }) ! panic("%{E.message}")
```

A statement has `run`, `select`, `value` and `query`, like the connection; after `query` the rows
are read with `db.fetch_row` or `db.next_row`. Values from a map go in by name and every
placeholder needs one. `close` releases the statement, and closing the connection releases them all.

`statement.reset()` stops a statement that is in the middle of its rows, like `db.finish()`;
its bound values stay, and it runs again from the start.

Values can also be bound by position (counted from 1) or by name with `bind_named`, which takes no
map and fills `?` too. Use `bind_text_bytes` and `bind_blob_bytes` to bind `local &[u8]` slices
without allocating a `String`. A value stays bound across runs until it is bound again or
`clear_binds()` resets every parameter to NULL:

```rust
let find = db.prepare("SELECT id, name, email FROM users WHERE age > ? AND city = ?") ! panic("%{E.message}")
find.bind(1, 18)                    // or bind_int, bind_float, bind_text, bind_text_bytes, bind_blob, bind_blob_bytes, bind_null
find.bind_text_bytes(2, city_bytes) // zero-copy from a ByteBuffer or &[u8] slice
find.query() ! panic("%{E.message}")
```

Statements also expose `bind_index(name)`, `parameter_count()`, `column_count()`,
`column_name(index)`, `column_decltype(index)`, `is_read_only()`, and `expanded_sql()`.

On an in-memory database (`bench/`), 50,000 runs of each:

| | `db.run` / `db.value` | prepared |
| --- | --- | --- |
| insert one row | 23 ms | 13 ms |
| select one row by id | 22 ms | 15 ms |

Reading rows by index instead of into maps, on the same in-memory setup (`bench/` with the
argument `rows`):

| | map | `next_row` + `col_string` | `next_row` + `col_view` |
| --- | --- | --- | --- |
| 100,000 single-row selects (3 columns, bound by position) | 1,620 ns/row, 1,067 B | 690 ns/row, 31 B | 620 ns/row, 0 B |
| 50-row select of 10 columns, every column read | 1,630-2,440 ns/row, 696-1,153 B | 370 ns/row, 132 B | 310 ns/row, 0 B |

Bytes are what the program allocated per row. The map rows of the 50-row select are `select`
(new maps) and `fetch_row` (one map reused), which read only 2 of the 10 columns.

## Statement cache

A query is prepared once and kept, so running it again with other values skips the parsing.
The cache holds 64 statements per connection; `db.statement_cache_size` changes that (0 disables
caching and finalizes each statement as soon as its query finishes), `db.clear_statement_cache()`
releases all cached statements immediately, and `db.statements_prepared` says how many statements
were prepared, to check that the cache is doing its work.

## With valk-sql

`sqlite.database(con)` turns a connection into a `sql.Db` of the
[valk-sql](https://github.com/0xlorenz/valk-sql) package, which gives every database the same
API: a query builder, migrations, connection pools, and rows read into your own classes. The
same program then runs on another database by opening it with that driver instead.

```rust
use sql
use sqlite

let db = sqlite.database(sqlite.open("app.db") ! panic("%{E.message}"))
db.exec("INSERT INTO users (name, age) VALUES (:name, :age)", .{ "name" => "Ada", "age" => 36 }) ! panic("%{E.message}")
let rows = db.all("SELECT * FROM users WHERE age > :age", .{ "age" => 18 }) ! panic("%{E.message}")
```

The connection's own API stays available next to it. `SqlRows` also implements `sql.ColumnarRows`
(unwrapped via `sqlite.as_columnar(rows)` or `match rows { sqlite.SqlRows as cr => ... }`) for
zero-map `sql.RowScanner[T]` scanning.

## Development

`make deps` fetches the `valk-sql` package the `database()` adapter needs; the tests build
against it from `vendor/`.

`make test` runs the suite, which needs nothing but SQLite; databases are written under
`tests/tmp`. `make example` builds and runs the example, `make lint` checks the sources and
`make docs` regenerates the API documentation. Override the compiler with
`make vc=/path/to/valk test`.

## Not supported

Database encryption (SEE/SQLCipher) and the session/changeset extension are not bound.

## License

[MIT](LICENSE).
