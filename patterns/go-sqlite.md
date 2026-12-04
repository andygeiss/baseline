# Pattern: SQLite in Production (Go)

**Tier 2** (shape — waived only on the record) · Last verified: 2026-11-10 · Driver: `modernc.org/sqlite` (pure Go)

**The pragmas, the single-writer pool, closing what it hands out, parameterized
queries, and rule 10's path guard are tier 1 and never waived.** Dropping any of the
first three loses data — rule 8 is the failure mode the single-writer pool itself
creates. Dropping the fourth hands over the database; dropping the guard lets a path
rewrite the DSN that carries the pragmas. `StrictPragmas`, its backstop, is tier 2.

SQLite is the default database. Configured correctly it serves thousands of requests
per second on one small box with zero operational overhead. Configured by default it
throws `SQLITE_BUSY` under the first concurrent write. This document is the difference.

## Opening the database

Pragmas go in the DSN so every pooled connection gets them:

```go
const pragmas = "?_pragma=busy_timeout(5000)" +
	"&_pragma=journal_mode(WAL)" +
	"&_pragma=synchronous(NORMAL)" +
	"&_pragma=foreign_keys(1)"

// uriEscaper keeps a path's "?", "#" and "%" out of the DSN's syntax (rule 10).
var uriEscaper = strings.NewReplacer("%", "%25", "?", "%3F", "#", "%23")

// openDB returns two pools over the same file: many readers, exactly one
// writer. Neither sql.Open touches the file — the first query does — so a
// missing directory surfaces when the migrations run, not here.
func openDB(path string) (readDB, writeDB *sql.DB, err error) {
	sqlite.StrictPragmas(true) // rule 10
	if strings.HasPrefix(path, "//") {
		path = "/" + strings.TrimLeft(path, "/") // "//" names a host
	} else if !filepath.IsAbs(path) {
		path = "./" + path // ":memory:" is a file; "" fails to open
	}
	path = uriEscaper.Replace(path)

	readDB, err = sql.Open("sqlite", "file:"+path+pragmas)
	if err != nil {
		return nil, nil, fmt.Errorf("open read pool: %w", err)
	}
	readDB.SetMaxOpenConns(max(4, runtime.NumCPU()))

	writeDB, err = sql.Open("sqlite", "file:"+path+pragmas+"&_txlock=immediate")
	if err != nil {
		readDB.Close() // already open — don't leak it on the way out
		return nil, nil, fmt.Errorf("open write pool: %w", err)
	}
	writeDB.SetMaxOpenConns(1)
	return readDB, writeDB, nil
}
```

The rules behind it — all MUST:

1. **WAL mode.** Readers never block the writer and vice versa. Non-negotiable.
2. **`busy_timeout(5000)`.** Waits instead of failing instantly with `SQLITE_BUSY`.
3. **`synchronous(NORMAL)`.** Safe in WAL mode (durable at checkpoint, atomic always);
   `FULL` costs an fsync per commit for little gain here.
4. **`foreign_keys(1)`.** Off by default in SQLite for historic reasons. Turn it on.
   It is also what makes an `ON DELETE` clause do anything, and those are a schema's whole
   answer to deleting a person ([go-data-deletion.md](go-data-deletion.md)).
5. **Single-writer pool.** SQLite has one writer at a time — model that in Go
   (`SetMaxOpenConns(1)`) instead of discovering it as lock errors. All INSERT/UPDATE/
   DELETE go through `writeDB`, all SELECTs through `readDB`. The store struct takes
   both and hides the split from callers.
6. **`_txlock=immediate` on the write pool.** Write transactions take the lock at
   `BEGIN`, not at first write — prevents deadlock-style upgrade failures.
7. **Every query takes a context** (`QueryRowContext`, `ExecContext`, `BeginTx`) so a
   disconnected client cancels its work. A *running* query stops within milliseconds, and
   so do a wait for a pooled connection and a wait for SQLite's write lock: from driver
   v1.61.0 the busy handler gives up once the context is done and returns the context's
   error. Rule 2's number still caps every wait for the lock; a context that ends sooner
   ends it sooner. From v1.61.1, `Commit` stops waiting once `BeginTx`'s context is done;
   `Rollback` ignores the context, and only rule 2's number bounds it.
8. **Every `Rows`, `Stmt` and `Tx` is closed on every path** — `defer rows.Close()`, and
   `defer tx.Rollback()` after a successful `BeginTx`. On a one-connection write pool a
   leaked `Rows` or `Tx` is not a slow leak: it holds the connection until its context
   ends — forever, under a ticker's or `context.Background()` — and every later write
   waits behind it. `busy_timeout` never fires, because the wait is in Go's pool rather
   than in SQLite. Draining a `Rows` to the end releases it, so the happy path hides this
   and only `break`, an early `return`, and the error path wedge.
9. **`rows.Err()` after the loop.** `rows.Next()` returns false for "done" and for
   "failed"; without the check a truncated result set reads as an empty one.
10. **The path is made a file name; `StrictPragmas` backs it up.** The configured path
    (`DATABASE_URL` in a web application) is a path, never a URI, but a `file:` DSN reads
    `?`, `#`, `%`, a leading `//`, `""` and `:memory:` as syntax: another file, a dropped
    pragma, or a database that vanishes. So `openDB` collapses a leading `//`, puts `./`
    before a relative path, and escapes `?`, `#` and `%`. That is the first guard. Every
    other character reaches SQLite unchanged, read the Unix way. Escape those characters,
    never refuse them: `t.TempDir()` can hold `#` and `%`. A relative path starting
    `file:` is a URI wherever SQLite takes a file name, `VACUUM INTO` included, so it too
    gets `./`. Before moving a project with a database onto this `openDB`, check every
    value it is given for any of the six. `sqlite.StrictPragmas(true)` is the second
    guard, a backstop, and tier 2: with the path escaped only the constant reaches the
    DSN's query. Process-wide, it refuses a `_pragma` value that holds more than one
    statement, before any pragma runs, and nothing else. Import the driver by name, not as
    `_`, to call it.

## Schema migrations

Forward-only, embedded, applied at boot. No migration framework:

- `internal/store/migrations/0001_create_games.sql`, `0002_...` — ordered, immutable
  once merged. New change = new file, never edit an old one.
- At startup, inside one transaction on `writeDB`: read `PRAGMA user_version`, apply
  each `.sql` file with a number greater than it (sorted via `fs.Glob`), set
  `user_version` to the last applied number. Fail the boot on any error.
- No down migrations. Roll forward; restore from backup for disasters.
- **No migration drops a table a foreign key names:**
  [go-data-deletion.md](go-data-deletion.md) rule 6 says what the drop takes with it,
  and what to do instead.

## Backups

**The question every project MUST answer before launch: if the server disappears
right now, what have you lost?** The database is one file on one machine, and so
is any snapshot written beside it, and so is any upload directory
([go-file-uploads.md](go-file-uploads.md)). A dead disk takes them all in the same second.

Three answers are legitimate — "I don't know" is not:

| Answer | What you run | Recovery point |
|---|---|---|
| **"Nothing that matters."** The data rebuilds from somewhere else, or nobody would miss it. | Nothing. Record the decision in the README so the next person sees a choice, not an oversight. | — |
| **"Up to a day."** | `VACUUM INTO` on a timer, **plus** a second mechanism that copies the snapshot, and any upload directory, off the machine. | The last snapshot that left the box |
| **"Seconds."** Anything users create and expect to find again. | Continuous replication of the WAL to storage somewhere else. The deployment provides it; the operations repository has the runbook. The WAL holds no upload directory: the project copies one off the machine just as often. | Seconds |

`VACUUM INTO` gives a consistent snapshot, and in WAL mode it blocks no writer:

```go
// The snapshot goes beside the database, built from that file's own directory:
// every other path may be read-only, and VACUUM INTO resolves a relative path
// against the process's working directory, not the database's.
dir := filepath.Dir(cfg.DatabaseURL)
// One fixed temporary name, never the day's own: VACUUM INTO refuses a file that
// exists, which is every run after the day's first, and a stop mid-copy would
// leave half a database under the name a restore reads.
tmp := filepath.Join(dir, "snapshot.tmp")
if !filepath.IsAbs(tmp) {
	tmp = "./" + tmp // a leading "file:" would make it a URI (rule 10)
}
if err := os.Remove(tmp); err != nil && !errors.Is(err, fs.ErrNotExist) {
	return err
}
// The read pool, never the write pool: this statement only reads, so running
// it on the single write connection would starve writes for its whole duration.
if _, err := readDB.ExecContext(ctx, "VACUUM INTO ?", tmp); err != nil {
	return err
}
return os.Rename(tmp, filepath.Join(dir, "app-"+day+".db"))
```

The ticker that writes a snapshot then deletes the older ones:
[go-data-deletion.md](go-data-deletion.md) says why, and how many stay.

That placement is also its limit — the snapshot is on the same disk as the thing
it protects, so *getting it off the box is a separate job with its own
credentials and its own rehearsal*. Budget for that before picking this row.

`cp` of a live database file is **not** a backup (torn pages). Whichever row you
pick, restore from it once, on purpose, before launch — not during the incident.

## Testing

Store tests run against real SQLite — the SQL is the unit under test:

```go
db := newTestDB(t) // opens file in t.TempDir() with the production pragmas+migrations
```

Use a temp file, not `:memory:` — in-memory databases vanish per-connection under a
pool and silently diverge from WAL behavior. `t.TempDir()` cleans up automatically.

**`newTestDB` also asserts both pools are idle at the end**, which is the only thing that
mechanically catches rule 8 — `go vet` and `staticcheck` report none of it. Call it in
the test or subtest that uses the database, never above a loop of subtests: a leak made
under a subtest's `t.Context()` is released soon after that subtest ends, and an outer
cleanup sees only the last subtest's. A handler's leak is seen rarely, for the same
reason.

```go
// Registered after the Close cleanup, so LIFO runs this one first.
t.Cleanup(func() {
	for name, db := range map[string]*sql.DB{"read": readDB, "write": writeDB} {
		if n := db.Stats().InUse; n != 0 {
			t.Errorf("%s pool: %d connection(s) still in use — a Rows or Tx was not closed", name, n)
		}
	}
})
```

## Query conventions

- Plain SQL strings next to the store methods. No ORM, no query builder.
- Parameterized queries only (`?` placeholders) — string-built SQL is banned. SQLite
  binds values only, so a table name or a pragma's value (`PRAGMA user_version = 3`) is
  formatted in, from a value the program made itself and never from a request.
- `errors.Is(err, sql.ErrNoRows)` → translate to `domain.ErrNotFound` at the store
  boundary (sentinels live in `domain` — see
  [go-errors-logging.md](go-errors-logging.md)); callers never see `database/sql` errors.
- Timestamps stored as UTC RFC 3339 text or Unix integers — pick per project, never mix.
  That choice reaches further than it looks: a `time.Time` from `time.Unix` carries the
  process's local zone, so what happens to one of these on the way to a page is
  [time-and-dates.md](time-and-dates.md).
