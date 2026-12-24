
# Documentation

Namespaces: [main](#main)

---

# main

## Enums for 'main'

```js
// Action code passed to a `Connection.set_authorizer` callback.
+ enum AuthAction { create_index, create_table, create_temp_index, create_temp_table, create_temp_trigger, create_temp_view, create_trigger, create_view, delete, drop_index, drop_table, drop_temp_index, drop_temp_table, drop_temp_trigger, drop_temp_view, drop_trigger, drop_view, insert, pragma, read, select, transaction, update, attach, detach, alter_table, reindex, analyze, create_vtable, drop_vtable, function, savepoint, recursive, unknown }
// Decision returned by a `Connection.set_authorizer` callback.
+ enum AuthDecision { allow, deny, ignore }
// How hard `Connection.checkpoint` tries, the modes of `sqlite3_wal_checkpoint_v2`.
+ enum Checkpoint { passive, full, restart, truncate }
// How SQLite keeps the rollback journal, which decides how readers and writers get along.
+ enum Journal { wal, delete, truncate, persist, memory, off, keep }
// Run-time limits enforced by SQLite on a connection (`sqlite3_limit`), useful for defending against resource exhaustion on complex or untrusted queries.
+ enum Limit { length, sql_length, column, expr_depth, compound_select, vdbe_op, function_arg, attached, like_pattern_length, variable_number, trigger_depth, worker_threads }
// How aggressively SQLite flushes writes to disk (`PRAGMA synchronous`).
+ enum Synchronous { off, normal, full, extra, keep }
// The kinds of `Value`, which are the storage classes of SQLite.
+ enum TYPE { null, int, float, string, blob }
// Where SQLite stores temporary tables and indices (`PRAGMA temp_store`).
+ enum TempStore { default, file, memory, keep }
// Locking behavior when starting a SQLite transaction.
+ enum TransactionMode { deferred, immediate, exclusive }
// The transaction state of a database schema (`sqlite3_txn_state`).
+ enum TxnState { none, read, write }
// Row modification kind reported to `Connection.update_hook`.
+ enum UpdateOp { insert, delete, update }
```

### AuthAction

Action code passed to a `Connection.set_authorizer` callback.

### AuthDecision

Decision returned by a `Connection.set_authorizer` callback.

### Checkpoint

How hard `Connection.checkpoint` tries, the modes of `sqlite3_wal_checkpoint_v2`.

### Journal

How SQLite keeps the rollback journal, which decides how readers and writers get along.

### Limit

Run-time limits enforced by SQLite on a connection (`sqlite3_limit`), useful for defending
against resource exhaustion on complex or untrusted queries.

### Synchronous

How aggressively SQLite flushes writes to disk (`PRAGMA synchronous`).

### TYPE

The kinds of `Value`, which are the storage classes of SQLite.

### TempStore

Where SQLite stores temporary tables and indices (`PRAGMA temp_store`).

### TransactionMode

Locking behavior when starting a SQLite transaction.

### TxnState

The transaction state of a database schema (`sqlite3_txn_state`).

### UpdateOp

Row modification kind reported to `Connection.update_hook`.

## Functions for 'main'

```js
// Unwraps a `sql.Rows` returned by `sqlite.database` as `sql.ColumnarRows` for zero-map `sql.RowScanner[T]` scanning, or returns `null` if `rows` came from another driver.
+ fn as_columnar(rows: Rows) ?ColumnarRows
// Converts any supported value (integers, floats, bools, text, json values, and nullable versions of those) into a `Value`.
+ fn convert(ndata: $T) Value
// Returns the connection as a `sql.Db`, the database type of the `valk-sql` package.
+ fn database(con: Connection) Db
// Returns whether the linked SQLite library was compiled with `option` (e.g. `"ENABLE_FTS5"`).
+ fn has_compile_option(option: local &[u8]) bool
// Returns whether the linked SQLite library has FTS5 full-text search enabled.
+ fn has_fts5() bool
// Returns whether the linked SQLite library supports JSON functions (built-in since SQLite 3.38, or compiled with `ENABLE_JSON1`).
+ fn has_json() bool
// Opens a database file, creating it when it does not exist.
+ fn open(path: String, options: OpenOptions (.{})) Connection !Error
// Opens a database that lives in memory and disappears when the connection closes.
+ fn open_memory(options: OpenOptions (.{})) Connection !Error
// Opens a database file with production WAL tuning (`OpenOptions.wal()`): WAL journal, `synchronous = NORMAL`, `foreign_keys = ON`, `temp_store = MEMORY`, 64 MiB cache, and 256 MiB mmap.
+ fn open_wal(path: String, busy_timeout_ms: uint (5000)) Connection !Error
// Returns `?, ?, ?` for `count` values, to write an `IN (...)` list.
+ fn placeholders(count: uint) String
// The SQLite version the program is linked against, such as `3.45.1`.
+ fn version() String
```

### as_columnar

Unwraps a `sql.Rows` returned by `sqlite.database` as `sql.ColumnarRows` for zero-map
`sql.RowScanner[T]` scanning, or returns `null` if `rows` came from another driver.

### convert

Converts any supported value (integers, floats, bools, text, json values, and nullable
versions of those) into a `Value`.

### database

Returns the connection as a `sql.Db`, the database type of the `valk-sql` package.

Everything `valk-sql` offers — the query builder, migrations, pools, rows read into your own
classes — then works on this database, and the same code runs on MySQL or Postgres by
opening it with their driver instead.

The connection itself stays usable: this is a view of it, not a replacement.

```valk
use sql
use sqlite

let db = sqlite.database(sqlite.open("app.db") ! panic("%{E.message}"))
db.exec("INSERT INTO users (name) VALUES (?)", .{ sql.Value.of("Ada") }) ! panic("%{E.message}")
```

### has_compile_option

Returns whether the linked SQLite library was compiled with `option` (e.g. `"ENABLE_FTS5"`).

### has_fts5

Returns whether the linked SQLite library has FTS5 full-text search enabled.

### has_json

Returns whether the linked SQLite library supports JSON functions (built-in since SQLite 3.38,
or compiled with `ENABLE_JSON1`).

### open

Opens a database file, creating it when it does not exist.

The directories above it are not created. `:memory:` opens a database that lives in memory
and disappears with the connection; `open_memory` says that more clearly.

```valk
let db = sqlite.open("app.db") ! panic("Cannot open: %{E.message}")
defer db.close()
```

### open_memory

Opens a database that lives in memory and disappears when the connection closes.

Every connection gets its own: two of them never see the same data.

### open_wal

Opens a database file with production WAL tuning (`OpenOptions.wal()`): WAL journal,
`synchronous = NORMAL`, `foreign_keys = ON`, `temp_store = MEMORY`, 64 MiB cache, and 256 MiB mmap.

### placeholders

Returns `?, ?, ?` for `count` values, to write an `IN (...)` list.

SQLite binds one value per placeholder, so a list needs as many as it has values. The values
themselves go in with `bindv`, in the same order.

```valk
let ids = Array[uint]{ 1, 2, 3 }
each ids as id : db.bindv(id)
let rows = db.select("SELECT * FROM users WHERE id IN (" + sqlite.placeholders(ids.length) + ")") ! panic("%{E.message}")
```

### version

The SQLite version the program is linked against, such as `3.45.1`.

## Classes for 'main'

```js
// What an aggregate function does with the rows it is given.
+ interface Aggregate {
    // Returns the result, after the last row.
    + fn finish() Value !Error
    // Takes one row into the result.
    + fn step(args: Array[Value]) void !Error
}
```

### Aggregate

What an aggregate function does with the rows it is given.

One of these is made for every aggregation: `step` is called once per row and `finish`
returns the answer. An error thrown by either reaches the query.

#### finish

Returns the result, after the last row.

#### step

Takes one row into the result.

```js
// Settings for `Connection.backup_to` and `Connection.backup_from`.
+ class BackupOptions {
    // Attached database name on the destination connection (default `"main"`).
    + dest_name: String
    // Maximum number of consecutive busy/locked retries before failing with `busy`. `0` keeps retrying until the backup finishes or hits another error.
    + max_retries: uint
    // Optional callback invoked after each successful step with `(remaining_pages, total_pages)`.
    + on_progress: ?fn(uint, uint)()
    // How many pages to copy in each step. Stepping in chunks yields locks between steps so concurrent writers can proceed; `0` copies every page in a single step.
    + pages_per_step: uint
    // How long to sleep (in milliseconds) after a `SQLITE_BUSY` or `SQLITE_LOCKED` step before retrying.
    + sleep_ms: uint
    // Attached database name on the source connection (default `"main"`).
    + source_name: String
}
```

### BackupOptions

Settings for `Connection.backup_to` and `Connection.backup_from`.

#### dest_name

Attached database name on the destination connection (default `"main"`).

#### max_retries

Maximum number of consecutive busy/locked retries before failing with `busy`. `0` keeps
retrying until the backup finishes or hits another error.

#### on_progress

Optional callback invoked after each successful step with `(remaining_pages, total_pages)`.

#### pages_per_step

How many pages to copy in each step. Stepping in chunks yields locks between steps so
concurrent writers can proceed; `0` copies every page in a single step.

#### sleep_ms

How long to sleep (in milliseconds) after a `SQLITE_BUSY` or `SQLITE_LOCKED` step before
retrying.

#### source_name

Attached database name on the source connection (default `"main"`).

```js
// A handle for streaming reads and in-place writes on a single BLOB column without loading the entire payload into memory.
+ class Blob {
    ~ closed: bool

    // Closes the blob handle. Safe to call more than once.
    + fn close() void
    // Reads up to `length` bytes starting at `offset` into a new `String`.
    + fn read(offset: uint, length: uint) String !Error
    // Reads the entire BLOB into a new `String`.
    + fn read_all() String !Error
    // Reads up to `out.length` bytes starting at `offset` directly into `out`, returning the number of bytes read (0 when `offset` is at or past the end of the BLOB).
    + fn read_into(offset: uint, out: local mut &[u8]) uint !Error
    // Retargets this blob handle to another row in the same table and column without reopening.
    + fn reopen(rowid: int) void !Error
    // Returns the size of the BLOB in bytes, or 0 when closed.
    + fn size() uint
    // Writes `data` into the BLOB starting at `offset`. The blob must have been opened with `writable: true`, and `offset + data.length` must not exceed `size()`.
    + fn write_at(offset: uint, data: local &[u8]) void !Error
}
```

### Blob

A handle for streaming reads and in-place writes on a single BLOB column without loading
the entire payload into memory.

Created by `Connection.open_blob`. SQLite cannot resize a BLOB through this interface, so
allocate the desired size first (for example with `zeroblob(:size)`). Call `close()` when
finished; closing the connection or garbage collection also closes the handle.

```valk
db.run("INSERT INTO files (data) VALUES (zeroblob(:n))", .{ "n" => 1024 * 1024 }) ! panic("%{E.message}")
let blob = db.open_blob("files", "data", db.last_insert_id, true) ! panic("%{E.message}")
defer blob.close()
blob.write_at(0, chunk) ! panic("%{E.message}")
```

#### close

Closes the blob handle. Safe to call more than once.

#### read

Reads up to `length` bytes starting at `offset` into a new `String`.

#### read_all

Reads the entire BLOB into a new `String`.

#### read_into

Reads up to `out.length` bytes starting at `offset` directly into `out`, returning the
number of bytes read (0 when `offset` is at or past the end of the BLOB).

#### reopen

Retargets this blob handle to another row in the same table and column without reopening.

#### size

Returns the size of the BLOB in bytes, or 0 when closed.

#### write_at

Writes `data` into the BLOB starting at `offset`. The blob must have been opened with
`writable: true`, and `offset + data.length` must not exceed `size()`.

```js
// What a checkpoint did. After `truncate` both counts are 0, since the WAL is then empty.
+ class CheckpointResult {
    // Whether a `full`, `restart` or `truncate` checkpoint gave up waiting, after the busy timeout, and copied only what it could.
    + busy: bool
    // The pages of the WAL that are now in the database file.
    + checkpointed_pages: uint
    // The pages in the WAL.
    + wal_pages: uint
}
```

### CheckpointResult

What a checkpoint did. After `truncate` both counts are 0, since the WAL is then empty.

#### busy

Whether a `full`, `restart` or `truncate` checkpoint gave up waiting, after the busy
timeout, and copied only what it could.

#### checkpointed_pages

The pages of the WAL that are now in the database file.

#### wal_pages

The pages in the WAL.

```js
// Schema metadata for a table column returned by `Connection.table_column_metadata`.
+ class ColumnMetadata {
    // Whether the column is `AUTOINCREMENT`.
    + auto_increment: bool
    // Default collation sequence name (e.g. `"BINARY"`, `"NOCASE"`).
    + collation: String
    // Declared SQL type of the column (e.g. `"INTEGER"`, `"TEXT"`), or `""` when untyped.
    + data_type: String
    // Whether the column has a `NOT NULL` constraint.
    + not_null: bool
    // Whether the column is part of the primary key.
    + primary_key: bool
}
```

### ColumnMetadata

Schema metadata for a table column returned by `Connection.table_column_metadata`.

#### auto_increment

Whether the column is `AUTOINCREMENT`.

#### collation

Default collation sequence name (e.g. `"BINARY"`, `"NOCASE"`).

#### data_type

Declared SQL type of the column (e.g. `"INTEGER"`, `"TEXT"`), or `""` when untyped.

#### not_null

Whether the column has a `NOT NULL` constraint.

#### primary_key

Whether the column is part of the primary key.

```js
// One connection to one database.
+ class Connection {
    // Rows changed by the last `INSERT`, `UPDATE` or `DELETE`; for a `SELECT` the number of rows that were read, known once every row has been fetched.
    ~+ affected_rows: uint
    // Whether the connection was closed.
    ~ closed: bool
    // The column names of the running query, in order.
    ~+ column_names: Array[String]
    // Prints every statement before it runs.
    + debug: bool
    // Whether the database lives in memory.
    + in_memory: bool
    // The rowid the last `INSERT` on this connection wrote.
    ~+ last_insert_id: int
    // The path the database was opened with.
    + path: String
    // Counts the statements that have run, so that the rows of a query can tell whether another statement took the connection from under them.
    ~+ query_serial: uint
    // How many prepared statements are kept. A query that is run again is prepared once and then reused while it stays in the cache.
    + statement_cache_size: uint
    // How many statements were prepared on this connection. A query that hits the cache does not raise it, so this tells whether the cache is doing its work.
    ~+ statements_prepared: uint

    // Copies the database file at `path` into this connection, replacing its contents.
    + fn backup_from(path: String, options: BackupOptions (.{})) void !Error
    // Copies the whole database into a file, while other connections keep using it.
    + fn backup_to(path: String, options: BackupOptions (.{})) void !Error
    // Copies this database directly into an already-open destination `Connection` (for example between two `:memory:` databases or from a file connection into an open `:memory:` snapshot).
    + fn backup_to_connection(dest: Connection, options: BackupOptions (.{})) void !Error
    // Starts a transaction.
    + fn begin(immediate: bool (false)) void !Error
    // Starts a transaction with an explicit locking mode (`deferred`, `immediate`, or `exclusive`).
    + fn begin_with(mode: TransactionMode) void !Error
    // Binds a value to the `:name` placeholder of the next query.
    + fn bind(name: String, value: $T) void
    // Binds a value to the next `?` placeholder of the next query.
    + fn bindv(value: $T) void
    // Returns the number of rows modified by the most recent `INSERT`, `UPDATE`, or `DELETE`.
    + fn changes() uint
    // Copies the pages of the WAL into the database file, as a commit does on its own every 1000 pages unless `set_wal_autocheckpoint` changed that.
    + fn checkpoint(mode: Checkpoint (Checkpoint.passive), db_name: ?String (null)) CheckpointResult !Error
    // Removes the values bound with `bind` and `bindv`.
    + fn clear_binds() void
    // Releases every cached prepared statement on this connection.
    + fn clear_statement_cache() void
    // Closes the connection and releases every prepared statement and open blob handle. Further calls throw `closed`.
    + fn close() void
    // Returns column `index` as a bool, like `Value.to_bool`.
    + fn col_bool(index: uint) bool
    // Like `col_bool`, but null for NULL.
    + fn col_bool_or_null(index: uint) ?bool
    // Returns the size in bytes of column `index` of the current row (0 for NULL or missing).
    + fn col_bytes(index: uint) uint
    // Appends the bytes of column `index` (text, blob, or formatted number) into `out` and returns the number of bytes written. NULL writes 0 bytes.
    + fn col_bytes_into(index: uint, out: ByteBuffer) uint
    // Returns the number of columns of the current result.
    + fn col_count() uint
    // Returns the declared SQL type of column `index` (e.g. `"INTEGER"`, `"TEXT"`), or `""` for expressions, finished queries, or out-of-range columns.
    + fn col_decltype(index: uint) String
    // Returns column `index` as a float; text is parsed, NULL is 0.
    + fn col_float(index: uint) float
    // Like `col_float`, but null for NULL.
    + fn col_float_or_null(index: uint) ?float
    // Returns the index of the column named `name`.
    + fn col_index(name: String) uint !LookupError
    // Returns column `index` as an integer, converted the way SQLite converts: text is parsed, floats are truncated, NULL is 0.
    + fn col_int(index: uint) int
    // Like `col_int`, but null for NULL.
    + fn col_int_or_null(index: uint) ?int
    // Returns whether column `index` of the current row is NULL (or missing).
    + fn col_is_null(index: uint) bool
    // Returns the name of column `index`, or "" when there is no such column.
    + fn col_name(index: uint) String
    // Returns column `index` as a new string, "" for NULL; numbers are formatted.
    + fn col_string(index: uint) String
    // Like `col_string`, but null for NULL.
    + fn col_string_or_null(index: uint) ?String
    // Returns the kind of value in column `index` of the current row; `null` when there is no row or no such column.
    + fn col_type(index: uint) TYPE
    // Returns column `index` as an unsigned integer; negative values and NULL become 0.
    + fn col_uint(index: uint) uint
    // Like `col_uint`, but null for NULL.
    + fn col_uint_or_null(index: uint) ?uint
    // Returns column `index` as a `Value`, as `fetch_row` would put it in the map.
    + fn col_value(index: uint) Value
    // Returns a zero-copy byte view of column `index`, text or blob, without allocating; numbers are formatted into scratch storage and NULL returns an empty slice.
    + fn col_view(index: uint) &[u8]
    // Commits the open transaction.
    + fn commit() void !Error
    // Registers a callback invoked before a transaction commits.
    + fn commit_hook(handler: ?fn()(bool)) void !Error
    // Applies one or more pragma settings to this open connection.
    + fn configure_pragmas(options: PragmaOptions) void !Error
    // Registers an aggregate function, which SQL can use like `count` or `sum`.
    + fn create_aggregate(name: String, arg_count: int, new_state: fn()(Aggregate), deterministic: bool (false), direct_only: bool (false)) void !Error
    // Registers a collation: a way of ordering text, used with `COLLATE` and by an index.
    + fn create_collation(name: String, compare: fn(String, String)(int)) void !Error
    // Registers a zero-copy collation that receives direct byte slices over SQLite's UTF-8 text without allocating `String` copies on every comparison.
    + fn create_collation_bytes(name: String, compare: fn(local &[u8], local &[u8])(int)) void !Error
    // Registers a function that SQL on this connection can call.
    + fn create_function(name: String, arg_count: int, handler: fn(Array[Value])(Value !Error), deterministic: bool (false), direct_only: bool (false)) void !Error
    // Registers a SQL window function usable with `OVER (...)` (and also as a regular aggregate).
    + fn create_window_function(name: String, arg_count: int, new_state: fn()(WindowAggregate), deterministic: bool (false), direct_only: bool (false)) void !Error
    // Returns the file path of the database named `name` (default `"main"`), or `""` when the connection is closed, in-memory, temporary, or has no database with that name.
    + fn db_filename(name: String ("main")) String
    // Replaces database schema `db_name` (default `"main"`) on this connection with an in-memory database loaded from raw SQLite image bytes `data`.
    + fn deserialize(data: local &[u8], db_name: String ("main"), read_only: bool (false)) void !Error
    // Zero-allocation streaming query: runs `sql` and calls `body(this)` for every row so the caller can read columns directly with `col_int`, `col_view`, etc. Return `false` from `body` to stop early. Always finishes the statement on exit and returns the row count.
    + fn each_row(sql: String, body: local fn(Connection)(bool !Error), binds: ?Map[?Value] (null)) uint !Error
    // Enables or disables loading native SQLite extensions on this connection.
    + fn enable_load_extension(enabled: bool) void !Error
    // Runs one or more statements and reads no rows, for schema changes and scripts.
    + fn exec(sql: String) void !Error
    // Returns every row that is left.
    + fn fetch_all() Array[Map[Value]] !Error
    // Returns the next row, or null when there is none left.
    + fn fetch_one() ?Map[Value] !Error
    // Reads the next row into `row` and returns whether there was one.
    + fn fetch_row(row: Map[Value]) bool !Error
    // Returns the first column of the next row, or NULL when there is no row left.
    + fn fetch_value() Value !Error
    // Ends the running query: the rows it did not read are dropped and SQLite lets go of the statement, and of the read lock it holds. A query that was read to the end needs no call; this is for stopping early, such as after the first row.
    + fn finish() void
    // Returns the current value of the SQLite run-time `limit` on this connection.
    + fn get_limit(limit: Limit) int !Error
    // Returns the value of `PRAGMA name`, or "" when it has none.
    + fn get_pragma(name: String) String !Error
    // The `sqlite3*` of the connection, for calling a SQLite function this package does not wrap. Unsafe: it is invalid once the connection is closed, and it belongs to the thread of the connection like the connection itself.
    + fn handle() ptr
    // Returns whether a transaction is open.
    + fn in_transaction() bool
    // Stops the query that is running on this connection.
    + fn interrupt() void
    // Returns a thread-safe `InterruptHandle` that can cancel a running query on this connection from another thread.
    + fn interrupt_handle() InterruptHandle
    // Returns whether the database named `name` (default `"main"`) can only be read.
    + fn is_read_only(name: String ("main")) bool
    // Loads a native SQLite extension shared library from `path` (with optional C `entry_point` symbol name). Requires `enable_load_extension(true)` first.
    + fn load_extension(path: String, entry_point: ?String (null)) void !Error
    // Moves to the next row without building a map, and returns false when there is none left. Its columns are read with the `col_*` methods by index, from 0.
    + fn next_row() bool !Error
    // Runs a statement and returns its first row, or `null` when it answered with none. Ends the statement immediately so no read lock is held.
    + fn one(sql: String, binds: ?Map[?Value] (null)) ?Map[Value] !Error
    // Opens a BLOB column on row `rowid` for incremental streaming I/O without loading the entire value into memory.
    + fn open_blob(table: String, column: String, rowid: int, writable: bool (false), db_name: String ("main")) Blob !Error
    // Prepares a statement to run many times, with other values each time.
    + fn prepare(sql: String) Statement !Error
    // Registers a SQL profile callback (`SQLITE_TRACE_PROFILE`) invoked with `(sql, elapsed_ns)` when each statement finishes. Works alongside `trace`. Passing `null` disables it.
    + fn profile(handler: ?fn(String, uint)()) void !Error
    // Registers a progress callback invoked roughly every `steps` SQLite virtual machine instructions while a statement runs.
    + fn progress_handler(steps: uint, handler: ?fn()(bool)) void !Error
    // Runs one statement. Rows, if any, are read with `fetch_row`, `fetch_one`, `fetch_all` or `fetch_value`.
    + fn query(sql: String, binds: ?Map[?Value] (null)) void !Error
    // Forgets a savepoint, keeping everything that was done since.
    + fn release(name: String) void !Error
    // Releases as much non-essential memory (such as clean cache pages) held by this connection as possible.
    + fn release_memory() void !Error
    // Removes an aggregate function that was registered with `create_aggregate`.
    + fn remove_aggregate(name: String, arg_count: int) void !Error
    // Removes the authorizer installed with `set_authorizer`.
    + fn remove_authorizer() void !Error
    // Removes a collation that was registered with `create_collation` or `create_collation_bytes`.
    + fn remove_collation(name: String) void !Error
    // Removes the hook set with `commit_hook`.
    + fn remove_commit_hook() void
    // Removes a function that was registered with `create_function`.
    + fn remove_function(name: String, arg_count: int) void !Error
    // Removes the SQL profile callback set with `profile`.
    + fn remove_profile() void
    // Removes the hook set with `rollback_hook`.
    + fn remove_rollback_hook() void
    // Removes the SQL trace callback set with `trace`.
    + fn remove_trace() void
    // Removes the hook set with `update_hook`.
    + fn remove_update_hook() void
    // Removes the hook set with `wal_hook`. The automatic checkpoint stays off until `set_wal_autocheckpoint` turns it on again.
    + fn remove_wal_hook() void
    // Removes a window function that was registered with `create_window_function`.
    + fn remove_window_function(name: String, arg_count: int) void !Error
    // Rolls the open transaction back.
    + fn rollback() void !Error
    // Registers a callback invoked whenever a transaction is rolled back. Passing `null` removes the hook.
    + fn rollback_hook(handler: ?fn()()) void !Error
    // Rolls back to a savepoint, keeping the transaction itself open.
    + fn rollback_to(name: String) void !Error
    // Runs a statement that reads no rows, such as an `INSERT`, stepping through any produced rows (such as `RETURNING`), and returns how many rows it changed.
    + fn run(sql: String, binds: ?Map[?Value] (null)) uint !Error
    // Names a point inside a transaction that can be rolled back to on its own.
    + fn savepoint(name: String) void !Error
    // Runs a statement and returns the rows it answered with, in one call.
    + fn select(sql: String, binds: ?Map[?Value] (null)) Array[Map[Value]] !Error
    // Serializes database schema `db_name` (default `"main"`) into raw SQLite database file bytes.
    + fn serialize(db_name: String ("main")) String !Error
    // Appends the serialized bytes of database schema `db_name` (default `"main"`) directly into `out` and returns the number of bytes written.
    + fn serialize_into(out: ByteBuffer, db_name: String ("main")) uint !Error
    // Installs a SQL compile-time authorizer (`sqlite3_set_authorizer`).
    + fn set_authorizer(handler: ?fn(AuthAction, String, String, String, String)(AuthDecision)) void !Error
    // Sets how long statements wait for another connection to release a lock, in milliseconds, before throwing `busy`. Setting 0 disables waiting.
    + fn set_busy_timeout(ms: uint) void !Error
    // Sets the SQLite run-time `limit` on this connection to `value` and returns its previous value.
    + fn set_limit(limit: Limit, value: uint) int !Error
    // Runs `PRAGMA name = value`, for a setting this package has no option for.
    + fn set_pragma(name: String, value: String) void !Error
    // Sets after how many pages in the WAL a commit checkpoints it; 0 turns the automatic checkpoint off, so that only `checkpoint` does it. SQLite's default is 1000.
    + fn set_wal_autocheckpoint(pages: uint) void !Error
    // Returns schema metadata for `table.column` (optionally in schema `db_name`), throwing `syntax` when the table or column does not exist.
    + fn table_column_metadata(table: String, column: String, db_name: ?String (null)) ColumnMetadata !Error
    // Returns the total number of rows inserted, updated or deleted since this connection was opened.
    + fn total_changes() uint
    // Registers a SQL trace callback (`SQLITE_TRACE_STMT`) invoked with the expanded SQL text whenever a statement starts running. Works alongside `profile`. Passing `null` disables it.
    + fn trace(handler: ?fn(String)()) void !Error
    // Runs `body` inside a transaction, committing on success and rolling back automatically if `body` or `commit` throws an error.
    + fn transaction(body: local fn()(!Error), immediate: bool (false)) void !Error
    // Returns the transaction state (`none`, `read`, or `write`) of schema `db_name` (or the highest state across all attached schemas when `db_name` is `null`).
    + fn txn_state(db_name: ?String (null)) TxnState
    // Registers a callback invoked whenever a row is inserted, updated, or deleted in a rowid table: `handler(op, db_name, table, rowid)`. Passing `null` removes the hook.
    + fn update_hook(handler: ?fn(UpdateOp, String, String, int)()) void !Error
    // Rebuilds the database (or `schema` when given) in place to reclaim unused space.
    + fn vacuum(schema: ?String (null)) void !Error
    // Writes a compacted, defragmented copy of the database to `path` using `VACUUM INTO`. The target file must not already exist.
    + fn vacuum_into(path: String) void !Error
    // Runs a statement that answers with one value, and returns it.
    + fn value(sql: String, binds: ?Map[?Value] (null)) Value !Error
    // Calls `handler` after every commit to the WAL, with the number of pages the WAL then holds. That is the moment to tell a checkpoint thread that the WAL grew past a limit.
    + fn wal_hook(handler: fn(uint)()) void !Error
    // Runs `body` inside a named savepoint, releasing it on success and rolling back to and releasing it automatically if `body` throws an error.
    + fn with_savepoint(name: String, body: local fn()(!Error)) void !Error
    // Runs `body` inside a transaction with `mode` (`deferred`, `immediate`, or `exclusive`). When called while a transaction is already active, automatically uses a nested savepoint so transactional helpers compose safely.
    + fn with_transaction(body: local fn()(!Error), mode: TransactionMode (TransactionMode.deferred)) void !Error
}
```

### Connection

One connection to one database.

SQLite runs in the program itself, so a call does its work on the calling thread and blocks
it, coroutines included, until it is done. A connection belongs to one thread; give every
thread its own.

#### affected_rows

Rows changed by the last `INSERT`, `UPDATE` or `DELETE`; for a `SELECT` the number of
rows that were read, known once every row has been fetched.

#### closed

Whether the connection was closed.

#### column_names

The column names of the running query, in order.

#### debug

Prints every statement before it runs.

#### in_memory

Whether the database lives in memory.

#### last_insert_id

The rowid the last `INSERT` on this connection wrote.

#### path

The path the database was opened with.

#### query_serial

Counts the statements that have run, so that the rows of a query can tell whether
another statement took the connection from under them.

#### statement_cache_size

How many prepared statements are kept. A query that is run again is prepared once and
then reused while it stays in the cache.

#### statements_prepared

How many statements were prepared on this connection. A query that hits the cache does
not raise it, so this tells whether the cache is doing its work.

#### backup_from

Copies the database file at `path` into this connection, replacing its contents.

Useful for restoring from a backup or loading an on-disk database into an `:memory:`
connection. Any running query on this connection is ended first.

```valk
let mem = sqlite.open_memory() ! panic("%{E.message}")
mem.backup_from("snapshot.db") ! panic("%{E.message}")
```

#### backup_to

Copies the whole database into a file, while other connections keep using it.

This is SQLite's online backup: copying the file with `fs.copy` while a write is going
on can give a damaged copy, and this cannot. By default pages are copied in chunks with
automatic retry on `busy`/`locked` so concurrent writers can continue. An existing file
at `path` is overwritten.

```valk
db.backup_to("backup-" + time.DateTime.now().format("Y-m-d") + ".db") ! panic("%{E.message}")
```

#### backup_to_connection

Copies this database directly into an already-open destination `Connection` (for example
between two `:memory:` databases or from a file connection into an open `:memory:` snapshot).

#### begin

Starts a transaction.

`immediate` takes the write lock at once instead of at the first write, which is what a
transaction that reads a value and then writes it back wants: without it, two such
transactions can both read, and the second one to write is thrown out with `busy`.

#### begin_with

Starts a transaction with an explicit locking mode (`deferred`, `immediate`, or `exclusive`).

#### bind

Binds a value to the `:name` placeholder of the next query.

The value stays bound until the query runs, and a name that the query does not use is
ignored, so settings that every query shares can be bound once.

#### bindv

Binds a value to the next `?` placeholder of the next query.

#### changes

Returns the number of rows modified by the most recent `INSERT`, `UPDATE`, or `DELETE`.

#### checkpoint

Copies the pages of the WAL into the database file, as a commit does on its own every
1000 pages unless `set_wal_autocheckpoint` changed that.

Pass `db_name` to checkpoint a specific attached database (e.g. `"main"` or an attached
schema name); `null` checkpoints all attached databases.

A program that writes a lot can turn the automatic checkpoint off on its writers and run
this from a connection of its own on another thread, so that no commit has to wait for
one. Any running query on this connection is ended first.

```valk
let result = db.checkpoint(sqlite.Checkpoint.truncate) ! panic("%{E.message}")
```

#### clear_binds

Removes the values bound with `bind` and `bindv`.

#### clear_statement_cache

Releases every cached prepared statement on this connection.

#### close

Closes the connection and releases every prepared statement and open blob handle.
Further calls throw `closed`.

#### col_bool

Returns column `index` as a bool, like `Value.to_bool`.

#### col_bool_or_null

Like `col_bool`, but null for NULL.

#### col_bytes

Returns the size in bytes of column `index` of the current row (0 for NULL or missing).

#### col_bytes_into

Appends the bytes of column `index` (text, blob, or formatted number) into `out` and
returns the number of bytes written. NULL writes 0 bytes.

#### col_count

Returns the number of columns of the current result.

#### col_decltype

Returns the declared SQL type of column `index` (e.g. `"INTEGER"`, `"TEXT"`), or `""`
for expressions, finished queries, or out-of-range columns.

#### col_float

Returns column `index` as a float; text is parsed, NULL is 0.

#### col_float_or_null

Like `col_float`, but null for NULL.

#### col_index

Returns the index of the column named `name`.

#### col_int

Returns column `index` as an integer, converted the way SQLite converts: text is
parsed, floats are truncated, NULL is 0.

#### col_int_or_null

Like `col_int`, but null for NULL.

#### col_is_null

Returns whether column `index` of the current row is NULL (or missing).

#### col_name

Returns the name of column `index`, or "" when there is no such column.

#### col_string

Returns column `index` as a new string, "" for NULL; numbers are formatted.

#### col_string_or_null

Like `col_string`, but null for NULL.

#### col_type

Returns the kind of value in column `index` of the current row; `null` when there is
no row or no such column.

#### col_uint

Returns column `index` as an unsigned integer; negative values and NULL become 0.

#### col_uint_or_null

Like `col_uint`, but null for NULL.

#### col_value

Returns column `index` as a `Value`, as `fetch_row` would put it in the map.

#### col_view

Returns a zero-copy byte view of column `index`, text or blob, without allocating;
numbers are formatted into scratch storage and NULL returns an empty slice.

Multiple views from the same row remain valid together until the next row is read or
the query is finished.

#### commit

Commits the open transaction.

#### commit_hook

Registers a callback invoked before a transaction commits.

Return `true` to allow the commit, or `false` to turn the commit into a rollback
(causing the commit to throw `Error.constraint`). Passing `null` removes the hook.

#### configure_pragmas

Applies one or more pragma settings to this open connection.

#### create_aggregate

Registers an aggregate function, which SQL can use like `count` or `sum`.

`new_state` is called once per aggregation and returns the object that collects the
rows; `arg_count` is how many arguments the function takes, or -1 for any number.
`direct_only` restricts the aggregate to top-level SQL (`SQLITE_DIRECTONLY`).

```valk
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

db.create_aggregate("median", 1, fn() sqlite.Aggregate { return Median {} }) ! panic("%{E.message}")
let middle = db.value("SELECT median(score) FROM results") ! panic("%{E.message}")
```

#### create_collation

Registers a collation: a way of ordering text, used with `COLLATE` and by an index.

`compare` returns a negative number when `left` sorts first, 0 when they are equal, and a
positive number when `right` sorts first. It must be consistent, or the ordering of a
query becomes unpredictable: equal arguments always 0, and the same pair always the same
answer.

For zero-allocation comparisons on large sorts or indexes, prefer `create_collation_bytes`.

```valk
db.create_collation("nocase_unicode", fn(left: String, right: String) int {
    let a = left.lower()
    let b = right.lower()
    if a == b : return 0
    return a < b ? -1 : 1
}) ! panic("%{E.message}")

db.query("SELECT name FROM users ORDER BY name COLLATE nocase_unicode") ! panic("%{E.message}")
```

#### create_collation_bytes

Registers a zero-copy collation that receives direct byte slices over SQLite's UTF-8
text without allocating `String` copies on every comparison.

Ideal for large `ORDER BY` sorts and indexes where a string collation would allocate
twice per comparison.

#### create_function

Registers a function that SQL on this connection can call.

`arg_count` is how many arguments it takes, or -1 for any number. The handler is given
the arguments and returns the result; an error it throws reaches the query as a SQLite
error, so `db.query` throws `error` with that message.

`deterministic` says that the same arguments always give the same answer, which lets
SQLite use the function in an index or a `WHERE` clause it optimizes. Leave it off for a
function that reads a clock, a counter or anything else that changes.

`direct_only` restricts the function to top-level SQL statements, blocking it inside
triggers, views, and `CHECK` constraints (`SQLITE_DIRECTONLY`).

```valk
db.create_function("slugify", 1, fn(args: Array[sqlite.Value]) sqlite.Value !sqlite.Error {
    let text = (args.get(0) !? sqlite.Value.null()).to_string()
    return sqlite.Value.of(text.lower().replace(" ", "-"))
}, true) ! panic("%{E.message}")

let slug = db.value("SELECT slugify(title) FROM posts WHERE id = 1") ! panic("%{E.message}")
```

The handler runs while the query runs, on the same thread, so it may not use the
connection it was registered on.

#### create_window_function

Registers a SQL window function usable with `OVER (...)` (and also as a regular aggregate).

`new_state` creates a `WindowAggregate` per partition. `arg_count` is the argument count or
`-1` for variadic.

#### db_filename

Returns the file path of the database named `name` (default `"main"`), or `""` when the
connection is closed, in-memory, temporary, or has no database with that name.

#### deserialize

Replaces database schema `db_name` (default `"main"`) on this connection with an in-memory
database loaded from raw SQLite image bytes `data`.

Pass `read_only: true` to prevent writes to the loaded database. WAL header version bytes
(offsets 18 and 19) are automatically normalized to legacy rollback format so snapshots
serialized from WAL-mode databases load cleanly into memory.

#### each_row

Zero-allocation streaming query: runs `sql` and calls `body(this)` for every row so the
caller can read columns directly with `col_int`, `col_view`, etc. Return `false` from
`body` to stop early. Always finishes the statement on exit and returns the row count.

#### enable_load_extension

Enables or disables loading native SQLite extensions on this connection.

Disabled by default for security. Call `enable_load_extension(true)` before
`load_extension`, and optionally `enable_load_extension(false)` afterwards.

#### exec

Runs one or more statements and reads no rows, for schema changes and scripts.

The statements are separated by `;`. Placeholders cannot be used here; `query` is for
statements with values in them. Statements that produce rows (such as `RETURNING` or
`PRAGMA` statements) are stepped completely to the end.

#### fetch_all

Returns every row that is left.

#### fetch_one

Returns the next row, or null when there is none left.

#### fetch_row

Reads the next row into `row` and returns whether there was one.

The map is cleared first, so one map can be reused for every row of a query, which saves
an allocation per row.

```valk
let row: Map[sqlite.Value] = .{}
while db.fetch_row(row) ! panic("%{E.message}") {
    println(row["name"] ?? "")
}
```

#### fetch_value

Returns the first column of the next row, or NULL when there is no row left.

This is for the queries that answer with one value, such as `SELECT count(*) FROM users`.

#### finish

Ends the running query: the rows it did not read are dropped and SQLite lets go of the
statement, and of the read lock it holds. A query that was read to the end needs no
call; this is for stopping early, such as after the first row.

```valk
db.query("SELECT id FROM users WHERE name = :name", .{ "name" => name }) ! panic("%{E.message}")
let found = db.next_row() ! panic("%{E.message}")
let id = found ? db.col_int(0) : 0
db.finish()
```

Starting another query ends the running one as well.

#### get_limit

Returns the current value of the SQLite run-time `limit` on this connection.

#### get_pragma

Returns the value of `PRAGMA name`, or "" when it has none.

`name` must be a valid SQLite pragma identifier (optionally prefixed with `schema.`).

#### handle

The `sqlite3*` of the connection, for calling a SQLite function this package does not
wrap. Unsafe: it is invalid once the connection is closed, and it belongs to the thread
of the connection like the connection itself.

#### in_transaction

Returns whether a transaction is open.

#### interrupt

Stops the query that is running on this connection.

For stopping a running query safely from another thread, obtain an `InterruptHandle`
with `interrupt_handle()` and call `handle.interrupt()` on it instead.

#### interrupt_handle

Returns a thread-safe `InterruptHandle` that can cancel a running query on this
connection from another thread.

#### is_read_only

Returns whether the database named `name` (default `"main"`) can only be read.

#### load_extension

Loads a native SQLite extension shared library from `path` (with optional C `entry_point`
symbol name). Requires `enable_load_extension(true)` first.

#### next_row

Moves to the next row without building a map, and returns false when there is none
left. Its columns are read with the `col_*` methods by index, from 0.

```valk
db.query("SELECT id, name, email FROM users") ! panic("%{E.message}")
while db.next_row() ! panic("%{E.message}") {
    let id = db.col_int(0)
    let name = db.col_string(1)
    let email = db.col_string_or_null(2)
}
```

#### one

Runs a statement and returns its first row, or `null` when it answered with none.
Ends the statement immediately so no read lock is held.

#### open_blob

Opens a BLOB column on row `rowid` for incremental streaming I/O without loading the
entire value into memory.

Pass `writable: true` to allow `Blob.write_at`. `db_name` defaults to `"main"`.

#### prepare

Prepares a statement to run many times, with other values each time.

The SQL is parsed once, here; running the statement only binds its values. Values go in
by name from a map, for `:name`, `@name` and `$name`, or by position with
`Statement.bind`, which also fills `?`.

```valk
let find = db.prepare("SELECT * FROM users WHERE id = :id") ! panic("%{E.message}")
defer find.close()
let users = find.select(.{ "id" => 1 }) ! panic("%{E.message}")
```

#### profile

Registers a SQL profile callback (`SQLITE_TRACE_PROFILE`) invoked with `(sql, elapsed_ns)`
when each statement finishes. Works alongside `trace`. Passing `null` disables it.

#### progress_handler

Registers a progress callback invoked roughly every `steps` SQLite virtual machine
instructions while a statement runs.

Returning `true` from `handler` aborts the running query with `Error.interrupted`.
Passing `steps == 0` or `handler == null` removes any active progress handler.

```valk
let deadline = time.mono_ms() + 100
db.progress_handler(1000, fn() bool {
    return time.mono_ms() >= deadline
}) ! panic("%{E.message}")
```

#### query

Runs one statement. Rows, if any, are read with `fetch_row`, `fetch_one`, `fetch_all` or
`fetch_value`.

Values in `binds` are bound to the `:name` placeholders of the statement, next to what
`bind` and `bindv` bound earlier. SQLite understands `:name`, `@name`, `$name` and `?`,
and this package binds them all; a `?` takes the next value given to `bindv`.

The statement is prepared once and kept, so running it again with other values is
cheaper. Use `exec` for several statements at once.

```valk
db.query("SELECT * FROM users WHERE age > :age", .{ "age" => 18 }) ! panic("%{E.message}")
let users = db.fetch_all() ! panic("%{E.message}")
```

#### release

Forgets a savepoint, keeping everything that was done since.

#### release_memory

Releases as much non-essential memory (such as clean cache pages) held by this connection
as possible.

#### remove_aggregate

Removes an aggregate function that was registered with `create_aggregate`.

#### remove_authorizer

Removes the authorizer installed with `set_authorizer`.

#### remove_collation

Removes a collation that was registered with `create_collation` or
`create_collation_bytes`.

#### remove_commit_hook

Removes the hook set with `commit_hook`.

#### remove_function

Removes a function that was registered with `create_function`.

#### remove_profile

Removes the SQL profile callback set with `profile`.

#### remove_rollback_hook

Removes the hook set with `rollback_hook`.

#### remove_trace

Removes the SQL trace callback set with `trace`.

#### remove_update_hook

Removes the hook set with `update_hook`.

#### remove_wal_hook

Removes the hook set with `wal_hook`. The automatic checkpoint stays off until
`set_wal_autocheckpoint` turns it on again.

#### remove_window_function

Removes a window function that was registered with `create_window_function`.

#### rollback

Rolls the open transaction back.

#### rollback_hook

Registers a callback invoked whenever a transaction is rolled back. Passing `null` removes
the hook.

#### rollback_to

Rolls back to a savepoint, keeping the transaction itself open.

#### run

Runs a statement that reads no rows, such as an `INSERT`, stepping through any produced
rows (such as `RETURNING`), and returns how many rows it changed.

#### savepoint

Names a point inside a transaction that can be rolled back to on its own.

#### select

Runs a statement and returns the rows it answered with, in one call.

#### serialize

Serializes database schema `db_name` (default `"main"`) into raw SQLite database file bytes.

Useful for snapshotting an `:memory:` database, shipping test fixtures, or transferring a
compact database image over the network.

#### serialize_into

Appends the serialized bytes of database schema `db_name` (default `"main"`) directly into
`out` and returns the number of bytes written.

#### set_authorizer

Installs a SQL compile-time authorizer (`sqlite3_set_authorizer`).

Called during statement preparation with `(action, arg1, arg2, db_name, trigger_or_view)`.
Clears the statement cache so previously prepared statements cannot bypass the new policy.
Passing `null` removes the authorizer.

#### set_busy_timeout

Sets how long statements wait for another connection to release a lock, in milliseconds,
before throwing `busy`. Setting 0 disables waiting.

#### set_limit

Sets the SQLite run-time `limit` on this connection to `value` and returns its previous
value.

```valk
db.set_limit(sqlite.Limit.sql_length, 65536) ! panic("%{E.message}")
db.set_limit(sqlite.Limit.expr_depth, 100) ! panic("%{E.message}")
```

#### set_pragma

Runs `PRAGMA name = value`, for a setting this package has no option for.

`name` must be a valid SQLite pragma identifier (optionally prefixed with `schema.`).

#### set_wal_autocheckpoint

Sets after how many pages in the WAL a commit checkpoints it; 0 turns the automatic
checkpoint off, so that only `checkpoint` does it. SQLite's default is 1000.

SQLite does this with the WAL hook, so this removes a hook set with `wal_hook`, and
`wal_hook` turns the automatic checkpoint off.

#### table_column_metadata

Returns schema metadata for `table.column` (optionally in schema `db_name`), throwing
`syntax` when the table or column does not exist.

#### total_changes

Returns the total number of rows inserted, updated or deleted since this connection was
opened.

#### trace

Registers a SQL trace callback (`SQLITE_TRACE_STMT`) invoked with the expanded SQL text
whenever a statement starts running. Works alongside `profile`. Passing `null` disables it.

#### transaction

Runs `body` inside a transaction, committing on success and rolling back automatically if
`body` or `commit` throws an error.

```valk
db.transaction(fn() !sqlite.Error {
    db.run("UPDATE accounts SET balance = balance - 10 WHERE id = 1") !>
    db.run("UPDATE accounts SET balance = balance + 10 WHERE id = 2") !>
}, true) ! panic("%{E.message}")
```

#### txn_state

Returns the transaction state (`none`, `read`, or `write`) of schema `db_name` (or the
highest state across all attached schemas when `db_name` is `null`).

#### update_hook

Registers a callback invoked whenever a row is inserted, updated, or deleted in a rowid
table: `handler(op, db_name, table, rowid)`. Passing `null` removes the hook.

The handler runs inside the statement and must not modify the connection.

#### vacuum

Rebuilds the database (or `schema` when given) in place to reclaim unused space.

#### vacuum_into

Writes a compacted, defragmented copy of the database to `path` using `VACUUM INTO`.
The target file must not already exist.

#### value

Runs a statement that answers with one value, and returns it.

```valk
let total = (db.value("SELECT count(*) FROM users") ! panic("%{E.message}")).to_int()
```

#### wal_hook

Calls `handler` after every commit to the WAL, with the number of pages the WAL then
holds. That is the moment to tell a checkpoint thread that the WAL grew past a limit.

The handler runs inside the commit, on the thread of this connection, and may not use
the connection; keep it short, such as sending to a channel. Setting a hook turns the
automatic checkpoint off, and replaces an earlier hook.

```valk
db.wal_hook(fn(pages: uint) {
    if pages > 4000 : checkpoints.send(pages)
}) ! panic("%{E.message}")
```

#### with_savepoint

Runs `body` inside a named savepoint, releasing it on success and rolling back to and
releasing it automatically if `body` throws an error.

#### with_transaction

Runs `body` inside a transaction with `mode` (`deferred`, `immediate`, or `exclusive`).
When called while a transaction is already active, automatically uses a nested savepoint
so transactional helpers compose safely.

```js
// Thrown by every operation of this package.
+ union Error {
    open(String, int, String)
    syntax(String, int, String)
    constraint(String, int, String)
    busy(String, int, String)
    readonly(String, int, String)
    corrupt(String, int, String)
    interrupted(String, int, String)
    error(String, int, String)
    closed(String, int, String)

    + get message: String
    + get result_code: int
    + get sql: String
    + fn to_string() String
}
```

### Error

Thrown by every operation of this package.

Each variant carries `(message, result_code, sql)`. `result_code` holds the SQLite result code,
extended where SQLite has one, or `0` when there is none, so a caller that needs the exact
reason can look it up; `message` is the text SQLite gave; `sql` holds the statement that
failed, or `""` when none applies.

- `open(message, result_code, sql)`: the database file could not be opened or created.
- `syntax(message, result_code, sql)`: the SQL could not be prepared: a typo, an unknown table
  or column, or a placeholder that was not bound.
- `constraint(message, result_code, sql)`: a `UNIQUE`, `NOT NULL`, `CHECK` or foreign key rule
  was broken.
- `busy(message, result_code, sql)`: another connection held the database for longer than the
  busy timeout.
- `readonly(message, result_code, sql)`: the database was opened read-only, or the file cannot
  be written.
- `corrupt(message, result_code, sql)`: the file is not a database, or it is damaged.
- `interrupted(message, result_code, sql)`: `interrupt` was called from another thread while
  the query ran.
- `error(message, result_code, sql)`: any other answer from SQLite.
- `closed(message, result_code, sql)`: the connection or statement is closed.

```js
// A thread-safe handle for cancelling a running query on a `Connection` from another thread.
+ class InterruptHandle {
    // Interrupts any query currently running on the connection. Safe to call from any thread; does nothing if the connection is already closed.
    + fn interrupt() void
    // Returns whether the underlying connection has been closed.
    + fn is_closed() bool
}
```

### InterruptHandle

A thread-safe handle for cancelling a running query on a `Connection` from another thread.

Created by `Connection.interrupt_handle()`. Unlike calling `Connection.interrupt()` directly
across threads, an `InterruptHandle` is synchronized with `Connection.close()` so calling
`interrupt()` concurrently with or after `close()` is always memory-safe.

```valk
let handle: atomic sqlite.InterruptHandle = db.interrupt_handle()
// On another thread:
handle.interrupt()
```

#### interrupt

Interrupts any query currently running on the connection. Safe to call from any thread;
does nothing if the connection is already closed.

#### is_closed

Returns whether the underlying connection has been closed.

```js
// The settings a database is opened with.
+ class OpenOptions {
    // How long a statement waits for another connection to let go of the database, in milliseconds, before it throws `busy`.
    + busy_timeout_ms: uint
    // Page cache size (`PRAGMA cache_size`); negative values specify KiB (e.g. `-64000`).
    + cache_size: ?int
    // Creates the database when the file does not exist yet.
    + create: bool
    // Whether foreign keys are enforced. SQLite leaves them off; this package turns them on, since a foreign key that is not enforced is usually a surprise.
    + foreign_keys: bool
    // The journal mode to set. Left alone for a database in memory or opened read-only.
    + journal: Journal
    // Opens the database as an in-memory database (`SQLITE_OPEN_MEMORY`).
    + memory: bool
    // Memory-mapped I/O limit in bytes (`PRAGMA mmap_size`). Ignored for in-memory databases.
    + mmap_size: ?uint
    // Refuses to open a symbolic link (`SQLITE_OPEN_NOFOLLOW`).
    + nofollow: bool
    // Opens the database for reading only. Writing then throws `readonly`.
    + read_only: bool
    // Enables SQLite shared-cache mode (`SQLITE_OPEN_SHAREDCACHE`).
    + shared_cache: bool
    // The `PRAGMA synchronous` level to set. Left alone for a database in memory, opened read-only, or when set to `Synchronous.keep`.
    + synchronous: Synchronous
    // Where temporary tables are stored (`PRAGMA temp_store`).
    + temp_store: TempStore
    // Whether the path may be a `file:` URI with settings of its own.
    + uri: bool
    // After how many pages in the WAL a commit checkpoints it, see `Connection.set_wal_autocheckpoint`; 0 turns that off. Null keeps SQLite's 1000.
    + wal_autocheckpoint: ?uint

    // Returns production-tuned WAL open options: WAL journal, `synchronous = NORMAL`, `foreign_keys = ON`, `temp_store = MEMORY`, ~64 MiB page cache (`-64000`), and 256 MiB mmap.
    + static fn wal(busy_timeout_ms: uint (5000)) OpenOptions
}
```

### OpenOptions

The settings a database is opened with.

#### busy_timeout_ms

How long a statement waits for another connection to let go of the database, in
milliseconds, before it throws `busy`.

#### cache_size

Page cache size (`PRAGMA cache_size`); negative values specify KiB (e.g. `-64000`).

#### create

Creates the database when the file does not exist yet.

#### foreign_keys

Whether foreign keys are enforced. SQLite leaves them off; this package turns them on,
since a foreign key that is not enforced is usually a surprise.

#### journal

The journal mode to set. Left alone for a database in memory or opened read-only.

#### memory

Opens the database as an in-memory database (`SQLITE_OPEN_MEMORY`).

#### mmap_size

Memory-mapped I/O limit in bytes (`PRAGMA mmap_size`). Ignored for in-memory databases.

#### nofollow

Refuses to open a symbolic link (`SQLITE_OPEN_NOFOLLOW`).

#### read_only

Opens the database for reading only. Writing then throws `readonly`.

#### shared_cache

Enables SQLite shared-cache mode (`SQLITE_OPEN_SHAREDCACHE`).

#### synchronous

The `PRAGMA synchronous` level to set. Left alone for a database in memory, opened
read-only, or when set to `Synchronous.keep`.

#### temp_store

Where temporary tables are stored (`PRAGMA temp_store`).

#### uri

Whether the path may be a `file:` URI with settings of its own.

#### wal_autocheckpoint

After how many pages in the WAL a commit checkpoints it, see
`Connection.set_wal_autocheckpoint`; 0 turns that off. Null keeps SQLite's 1000.

#### wal

Returns production-tuned WAL open options: WAL journal, `synchronous = NORMAL`,
`foreign_keys = ON`, `temp_store = MEMORY`, ~64 MiB page cache (`-64000`), and 256 MiB mmap.

```js
// Pragma settings applied to an open connection by `Connection.configure_pragmas`.
+ class PragmaOptions {
    // Busy timeout in milliseconds; `null` leaves the current timeout unchanged.
    + busy_timeout_ms: ?uint
    // Page cache size (`PRAGMA cache_size`); negative values specify KiB (e.g. `-64000` for ~64 MiB).
    + cache_size: ?int
    // Enforces or disables foreign keys; `null` leaves unchanged.
    + foreign_keys: ?bool
    // Journal mode to set (`keep` leaves unchanged). Ignored for in-memory or read-only connections.
    + journal: Journal
    // Memory-mapped I/O limit in bytes (`PRAGMA mmap_size`); ignored for in-memory connections.
    + mmap_size: ?uint
    // Synchronous level (`keep` leaves unchanged). Ignored for in-memory or read-only connections.
    + synchronous: Synchronous
    // Where temporary tables are stored (`PRAGMA temp_store`).
    + temp_store: TempStore
    // WAL auto-checkpoint threshold in pages; `0` disables automatic checkpoints.
    + wal_autocheckpoint: ?uint
}
```

### PragmaOptions

Pragma settings applied to an open connection by `Connection.configure_pragmas`.

#### busy_timeout_ms

Busy timeout in milliseconds; `null` leaves the current timeout unchanged.

#### cache_size

Page cache size (`PRAGMA cache_size`); negative values specify KiB (e.g. `-64000` for ~64 MiB).

#### foreign_keys

Enforces or disables foreign keys; `null` leaves unchanged.

#### journal

Journal mode to set (`keep` leaves unchanged). Ignored for in-memory or read-only connections.

#### mmap_size

Memory-mapped I/O limit in bytes (`PRAGMA mmap_size`); ignored for in-memory connections.

#### synchronous

Synchronous level (`keep` leaves unchanged). Ignored for in-memory or read-only connections.

#### temp_store

Where temporary tables are stored (`PRAGMA temp_store`).

#### wal_autocheckpoint

WAL auto-checkpoint threshold in pages; `0` disables automatic checkpoints.

```js
// The rows of one query returned by `sqlite.database`.
+ class SqlRows is Rows, ColumnarRows {
    + fn close() void
    + fn column_names() Array[String]
    + fn next(row: Map[Value]) bool !Error
    + fn next_values(out: Array[Value]) bool !Error
}
```

### SqlRows

The rows of one query returned by `sqlite.database`.

Implements both `sql.Rows` and `sql.ColumnarRows` so `sql.RowScanner[T]` can scan rows by
column index without allocating or hashing a per-row `Map[sql.Value]`.

```js
// A statement prepared once and run as often as needed, made by `Connection.prepare`.
+ class Statement {
    // The SQL the statement was prepared from.
    ~+ sql: String

    // Binds `value` to placeholder `index`, counted from 1 in the order the placeholders first appear, as in SQL's `?1`. Integers, floats, bools, text, `Value`, `json.Value` and their nullable versions are taken.
    + fn bind(index: uint, value: $T) void
    // Binds bytes as a blob to placeholder `index`, see `bind`.
    + fn bind_blob(index: uint, data: String) void
    // Binds a byte slice as a blob to placeholder `index` without allocating a `String`.
    + fn bind_blob_bytes(index: uint, data: local &[u8]) void
    // Binds a float to placeholder `index`, see `bind`.
    + fn bind_float(index: uint, value: float) void
    // Returns the 1-based parameter index for placeholder `name` (either bare `"id"` or prefixed `":id"`, `"@id"`, `"$id"`). Throws `LookupError.missing` when not found.
    + fn bind_index(name: String) uint !LookupError
    // Binds an integer to placeholder `index`, see `bind`.
    + fn bind_int(index: uint, value: int) void
    // Binds `value` to the named placeholder `name` (bare `"id"` or prefixed `":id"`, `"@id"`, `"$id"`). Throws `closed` if the statement or connection is closed, or `syntax` if no placeholder has that name.
    + fn bind_named(name: String, value: $T) void !Error
    // Binds NULL to placeholder `index`, see `bind`.
    + fn bind_null(index: uint) void
    // Binds text to placeholder `index`, see `bind`.
    + fn bind_text(index: uint, text: String) void
    // Binds UTF-8 text from a byte slice to placeholder `index` without allocating a `String`.
    + fn bind_text_bytes(index: uint, text: local &[u8]) void
    // Binds a `Value` to placeholder `index`, see `bind`.
    + fn bind_value(index: uint, value: Value) void
    // Binds a zero-filled BLOB of `size` bytes to placeholder `index` without allocating it in memory — ideal before opening the row with `Connection.open_blob`.
    + fn bind_zeroblob(index: uint, size: uint) void
    // Resets every bound parameter on this statement back to NULL.
    + fn clear_binds() void
    // Releases the statement. Running it afterwards throws `closed`.
    + fn close() void
    // Returns the number of result columns produced by this statement.
    + fn column_count() uint
    // Returns the declared SQL type of result column `index` (e.g. `"INTEGER"`, `"TEXT"`), or `""` for expressions and out-of-range columns.
    + fn column_decltype(index: uint) String
    // Returns the name of result column `index` (0-based), or `""` when out of range.
    + fn column_name(index: uint) String
    // Runs the statement and streams rows with zero per-row map allocations, invoking `body` for each row (read columns with `col_int`, `col_view`, etc.). Stops early when `body` returns `false`, finishes the statement automatically, and returns how many rows were seen.
    + fn each_row(body: local fn(Connection)(bool !Error), values: ?Map[?Value] (null)) uint !Error
    // Returns the SQL of this statement with bound parameter values expanded, or `""` when closed.
    + fn expanded_sql() String
    // The `sqlite3_stmt*` of the statement, for calling a SQLite function this package does not wrap. Unsafe: it is invalid once the statement is closed, and stepping or resetting it directly confuses the connection.
    + fn handle() ptr
    // Returns true if the statement makes no direct changes to the database file.
    + fn is_read_only() bool
    // Runs the statement and returns the first row, or null when there is none. Ends the statement immediately so no read lock is held.
    + fn one(values: ?Map[?Value] (null)) ?Map[Value] !Error
    // Returns the number of bind parameters in this statement.
    + fn parameter_count() uint
    // Runs the statement with `values` bound to its `:name` placeholders. Rows, if any, are read with `next_row`, `fetch_row`, `fetch_one`, `fetch_all` or `fetch_value` of the connection.
    + fn query(values: ?Map[?Value] (null)) void !Error
    // Stops the statement when it is running, dropping the rows that were not read, so that SQLite lets go of what it holds. Its bound values stay. Running it again resets it as well, so this is only needed to let go early.
    + fn reset() void
    // Runs the statement, stepping through any produced rows (such as `RETURNING`), and returns how many rows it changed.
    + fn run(values: ?Map[?Value] (null)) uint !Error
    // Runs the statement and returns every row it answered with.
    + fn select(values: ?Map[?Value] (null)) Array[Map[Value]] !Error
    // Runs the statement and returns the first column of its first row, NULL when there is none.
    + fn value(values: ?Map[?Value] (null)) Value !Error
}
```

### Statement

A statement prepared once and run as often as needed, made by `Connection.prepare`.

Its values go in by name from a map, as with `Connection.query`, or by position with `bind`.
Its rows are read with `next_row` or the fetch methods of the connection. `close` releases it;
a statement that is dropped without that is released when it is collected, and closing its
connection finalizes it as well.

```valk
let insert = db.prepare("INSERT INTO users (name, age) VALUES (:name, :age)") ! panic("%{E.message}")
defer insert.close()
each people as person {
    insert.run(.{ "name" => person.name, "age" => person.age }) ! panic("%{E.message}")
}
```

#### sql

The SQL the statement was prepared from.

#### bind

Binds `value` to placeholder `index`, counted from 1 in the order the placeholders first
appear, as in SQL's `?1`. Integers, floats, bools, text, `Value`, `json.Value` and
their nullable versions are taken.

A value stays bound until it is bound again, over any number of runs; a placeholder
that never got one is NULL. An index the statement does not have throws `syntax` on the
next run.

```valk
let find = db.prepare("SELECT id, name FROM users WHERE age > ? AND city = ?") ! panic("%{E.message}")
find.bind(1, 18)
find.bind(2, "Ghent")
find.query() ! panic("%{E.message}")
```

#### bind_blob

Binds bytes as a blob to placeholder `index`, see `bind`.

#### bind_blob_bytes

Binds a byte slice as a blob to placeholder `index` without allocating a `String`.

#### bind_float

Binds a float to placeholder `index`, see `bind`.

#### bind_index

Returns the 1-based parameter index for placeholder `name` (either bare `"id"` or
prefixed `":id"`, `"@id"`, `"$id"`). Throws `LookupError.missing` when not found.

#### bind_int

Binds an integer to placeholder `index`, see `bind`.

#### bind_named

Binds `value` to the named placeholder `name` (bare `"id"` or prefixed `":id"`, `"@id"`,
`"$id"`). Throws `closed` if the statement or connection is closed, or `syntax` if no
placeholder has that name.

#### bind_null

Binds NULL to placeholder `index`, see `bind`.

#### bind_text

Binds text to placeholder `index`, see `bind`.

#### bind_text_bytes

Binds UTF-8 text from a byte slice to placeholder `index` without allocating a `String`.

#### bind_value

Binds a `Value` to placeholder `index`, see `bind`.

#### bind_zeroblob

Binds a zero-filled BLOB of `size` bytes to placeholder `index` without allocating it
in memory — ideal before opening the row with `Connection.open_blob`.

#### clear_binds

Resets every bound parameter on this statement back to NULL.

#### close

Releases the statement. Running it afterwards throws `closed`.

#### column_count

Returns the number of result columns produced by this statement.

#### column_decltype

Returns the declared SQL type of result column `index` (e.g. `"INTEGER"`, `"TEXT"`), or
`""` for expressions and out-of-range columns.

#### column_name

Returns the name of result column `index` (0-based), or `""` when out of range.

#### each_row

Runs the statement and streams rows with zero per-row map allocations, invoking `body`
for each row (read columns with `col_int`, `col_view`, etc.). Stops early when `body`
returns `false`, finishes the statement automatically, and returns how many rows were seen.

#### expanded_sql

Returns the SQL of this statement with bound parameter values expanded, or `""` when
closed.

#### handle

The `sqlite3_stmt*` of the statement, for calling a SQLite function this package does not
wrap. Unsafe: it is invalid once the statement is closed, and stepping or resetting it
directly confuses the connection.

#### is_read_only

Returns true if the statement makes no direct changes to the database file.

#### one

Runs the statement and returns the first row, or null when there is none.
Ends the statement immediately so no read lock is held.

#### parameter_count

Returns the number of bind parameters in this statement.

#### query

Runs the statement with `values` bound to its `:name` placeholders. Rows, if any, are
read with `next_row`, `fetch_row`, `fetch_one`, `fetch_all` or `fetch_value` of the
connection.

With `values`, every placeholder needs a value; a name without one throws `syntax`.
Without, the statement runs with what `bind` and the other bind methods bound.

#### reset

Stops the statement when it is running, dropping the rows that were not read, so that
SQLite lets go of what it holds. Its bound values stay. Running it again resets it as
well, so this is only needed to let go early.

#### run

Runs the statement, stepping through any produced rows (such as `RETURNING`), and returns
how many rows it changed.

#### select

Runs the statement and returns every row it answered with.

#### value

Runs the statement and returns the first column of its first row, NULL when there is
none.

```js
// A value read from a row, or bound to a query.
+ class Value {
    // Which of the kinds this value is.
    + type: TYPE

    // Returns a byte slice view of the value without copying for text and blobs; numbers are formatted and NULL returns an empty slice.
    + fn as_bytes() &[u8]
    // Returns whether the value is a blob.
    + fn is_blob() bool
    // Returns whether the value is NULL.
    + fn is_null() bool
    // Returns a NULL value.
    + static fn null() Value
    // Returns a text value.
    + static fn of(text: String) Value
    // Returns a blob value; the bytes are stored as they are.
    + static fn of_blob(data: String) Value
    // Returns a blob value copied from a byte slice.
    + static fn of_blob_bytes(data: local &[u8]) Value
    // Returns a floating point value.
    + static fn of_float(number: float) Value
    // Returns an integer value.
    + static fn of_int(number: int) Value
    // Returns the value as a bool: any number other than 0, and the texts `1`, `true`, `t`, `yes` and `on` (case-insensitive), are true.
    + fn to_bool() bool
    // Like `to_bool`, but null for NULL.
    + fn to_bool_or_null() ?bool
    // Returns the value as a float; text is parsed, NULL is 0.
    + fn to_float() float
    // Like `to_float`, but null for NULL.
    + fn to_float_or_null() ?float
    // Returns the value as an integer; text is parsed, floats are truncated, NULL is 0.
    + fn to_int() int
    // Like `to_int`, but null for NULL.
    + fn to_int_or_null() ?int
    // Parses the value as JSON. Returns json null when the text is not valid JSON.
    + fn to_json() Value
    // Returns the value as text; numbers are formatted, NULL becomes "".
    + fn to_string() String
    // Like `to_string`, but null for NULL, which tells an empty value apart from a missing one.
    + fn to_string_or_null() ?String
    // Returns the value as an unsigned integer; negative numbers become 0.
    + fn to_uint() uint
    // Like `to_uint`, but null for NULL.
    + fn to_uint_or_null() ?uint
}
```

### Value

A value read from a row, or bound to a query.

SQLite stores what it is given rather than what a column declares, so a column declared
`INTEGER` can hold text. `type` says what came back and the `to_*` methods convert.

#### type

Which of the kinds this value is.

#### as_bytes

Returns a byte slice view of the value without copying for text and blobs; numbers are
formatted and NULL returns an empty slice.

#### is_blob

Returns whether the value is a blob.

#### is_null

Returns whether the value is NULL.

#### null

Returns a NULL value.

#### of

Returns a text value.

#### of_blob

Returns a blob value; the bytes are stored as they are.

#### of_blob_bytes

Returns a blob value copied from a byte slice.

#### of_float

Returns a floating point value.

#### of_int

Returns an integer value.

#### to_bool

Returns the value as a bool: any number other than 0, and the texts `1`, `true`, `t`,
`yes` and `on` (case-insensitive), are true.

SQLite has no boolean type of its own; `true` and `false` in SQL are the numbers 1 and 0.

#### to_bool_or_null

Like `to_bool`, but null for NULL.

#### to_float

Returns the value as a float; text is parsed, NULL is 0.

#### to_float_or_null

Like `to_float`, but null for NULL.

#### to_int

Returns the value as an integer; text is parsed, floats are truncated, NULL is 0.

#### to_int_or_null

Like `to_int`, but null for NULL.

#### to_json

Parses the value as JSON. Returns json null when the text is not valid JSON.

#### to_string

Returns the value as text; numbers are formatted, NULL becomes "".

#### to_string_or_null

Like `to_string`, but null for NULL, which tells an empty value apart from a missing one.

#### to_uint

Returns the value as an unsigned integer; negative numbers become 0.

#### to_uint_or_null

Like `to_uint`, but null for NULL.

```js
// What a SQL window function does over a sliding frame of rows (`OVER (...)`).
+ interface WindowAggregate {
    // Returns the final value when the partition ends.
    + fn finish() Value !Error
    // Removes one row leaving the sliding window frame.
    + fn inverse(args: Array[Value]) void !Error
    // Adds one row entering the window frame.
    + fn step(args: Array[Value]) void !Error
    // Returns the current value of the window frame without destroying state.
    + fn value() Value !Error
}
```

### WindowAggregate

What a SQL window function does over a sliding frame of rows (`OVER (...)`).

`step` adds a row entering the frame, `inverse` removes a row leaving the frame, `value`
returns the current frame's result without resetting state, and `finish` returns the final
result for the partition.

#### finish

Returns the final value when the partition ends.

#### inverse

Removes one row leaving the sliding window frame.

#### step

Adds one row entering the window frame.

#### value

Returns the current value of the window frame without destroying state.
