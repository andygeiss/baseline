# Pattern: Deleting Data (Go)

**Tier 1** (safety — never waived) · Last verified: 2026-11-10

What a delete reaches, their queued mail and their bytes included, a credential resolving
to a row rather than to an id, a user id never handed out twice, the actor predicate on
the delete itself, and no migration dropping a table a foreign key names are tier 1. Which
tables anonymize rather than erase, where the confirmation lives, and how many snapshots
the binary keeps are tier 2: the first two decide how a delete reads, the last how long a
copy can outlive it.

Every other document here rules data arriving. This one rules data leaving, and it is the
one that composes: deleting a person touches their rows
([go-authorization.md](go-authorization.md)), their bytes
([go-file-uploads.md](go-file-uploads.md)), their queued mail
([go-email.md](go-email.md)), and every credential that names them
([go-auth-sessions.md](go-auth-sessions.md)). **A delete that misses one of those looks
exactly like a delete that did not** — the page says the account is gone, and the data is
still there.

## Decide what a delete means, table by table

Three answers, and every table holding a person's data gets exactly one.

| | What happens | For |
|---|---|---|
| **Erase** | The row goes. | What is only theirs: their games, their files, their tokens. |
| **Anonymize** | The row stays, the person is cut out of it. | Rows that are other people's context — a message in a shared room, an audit line. |
| **Refuse** | The delete fails while the row exists. | What a person may not walk away from: an unpaid invoice. |

**Write the answer beside the shared-rows line** [go-authorization.md](go-authorization.md)
*Say which rows are shared* already requires — same file, one line per table. A missing
cascade and a deliberate keep look identical in a schema, which is the same reason that
line exists.

## The schema is the delete

`foreign_keys(1)` is on ([go-sqlite.md](go-sqlite.md)), so those three answers are
declarations rather than code:

```sql
-- Erase. Index the child column: a parent delete runs
-- SELECT rowid FROM files WHERE user_id = ?, and without an index that is a
-- linear scan of the child table on every account deletion.
CREATE TABLE files (
	id      TEXT PRIMARY KEY,
	user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE
);
CREATE INDEX files_user_id ON files(user_id);

-- Anonymize. The message stays in the room; the author does not.
CREATE TABLE messages (
	id        TEXT PRIMARY KEY,
	room_id   TEXT NOT NULL REFERENCES rooms(id) ON DELETE CASCADE,
	author_id TEXT     NULL REFERENCES users(id) ON DELETE SET NULL,
	body      TEXT NOT NULL
);
CREATE INDEX messages_author_id ON messages(author_id);
CREATE INDEX messages_room_id ON messages(room_id);

-- Refuse. The DELETE errors while one of these exists.
CREATE TABLE invoices (
	id      TEXT PRIMARY KEY,
	user_id TEXT NOT NULL REFERENCES users(id) ON DELETE RESTRICT
);
CREATE INDEX invoices_user_id ON invoices(user_id);
```

The rules behind it — all MUST:

1. **The cascade is declared once, in the schema, never re-implemented in a handler.** A
   handler that deletes ten tables in order is ten places to forget the eleventh, and it
   forgets silently. Cascades are recursive, so a child's children go too.
2. **A `user_id` column with no `REFERENCES` clause cascades from nothing.** That is the
   whole failure mode: the delete succeeds, the table keeps the row, every test stays
   green. The test below is what finds it.
3. **`ON DELETE SET NULL` needs a nullable column and a render that handles the null.**
   Decide "deleted user" once, in a template helper — not on the six pages that show an
   author.
4. **`RESTRICT`, not `NO ACTION`.** Both refuse; RESTRICT reports it the moment the parent
   row is touched rather than at the end of the statement, which puts the intent in the
   schema and the error where it happened. The store maps that failure — extended code
   1811, not the 787 a plain foreign-key failure carries — to a sentinel
   like any other ([go-errors-logging.md](go-errors-logging.md)), and the handler tells
   the person what is holding their account open.
5. **One transaction, on the write pool:** `DELETE FROM users WHERE id = ? AND
   password_version = ?` (*Deleting is a write*) and the outbox delete by address
   (*Queued mail holds an address*). The cascade is the schema keeping its promise.
6. **A migration never drops a table a foreign key names,** its own included. `DROP
   TABLE` with foreign keys on runs an implicit `DELETE FROM` that fires every foreign key
   action, at every level: the children go, theirs with them, each `SET NULL` reference
   is lost, and the boot is green. Any `OR REPLACE` does the same to each row
   it replaces: write `ON CONFLICT … DO UPDATE`. Turning foreign keys off around the
   rebuild is closed to a migration that runs inside one transaction: `PRAGMA foreign_keys` is a
   no-op there, and a table renamed away takes its references with it. Change such a
   table in place, with `ALTER TABLE` and indexes: those lose no row.
   A change they cannot make — a `NOT NULL` reference on a table with rows is one — is
   not this runner's to run: stop and say so.

## A credential resolves to a row, not to an id

**Sessions are the hole no cascade reaches.** The session table is keyed by token and its
payload is opaque to SQL ([go-auth-sessions.md](go-auth-sessions.md)), so no foreign key
can name the user in it. Delete the person and their browser stays signed in — the id is
still in a session that is still valid for hours.

The fix is not a `user_id` column on the session table. It is that the middleware resolving
the credential loads the row:

```go
// "Signed in" means a user that exists, not an id written into a session twelve
// hours ago. One indexed read, and a deleted account is signed out everywhere it
// was signed in, with no session rows to hunt.
id := domain.UserID(a.sessions.GetString(r.Context(), "userID"))
if id == "" {
	a.redirectToLogin(w, r)
	return
}
// With the session's counter, put there as an int: GetInt answers 0 for an int64.
u, err := a.users.User(r.Context(), id, a.sessions.GetInt(r.Context(), "passwordVersion"))
if errors.Is(err, domain.ErrNotFound) {
	// The row is gone, so the cookie goes too. A failed destroy is tried again by
	// the next request, which is why its error is dropped.
	_ = a.sessions.Destroy(r.Context())
	a.redirectToLogin(w, r)
	return
}
if err != nil {
	a.serverError(w, r, err) // a database that is down is not a signed-out reader
	return
}
// The row, not the id it came from — go-auth-sessions.md rule 6.
next.ServeHTTP(w, r.WithContext(context.WithValue(r.Context(), userKey, u)))
```

- **An open WebSocket outlives that check**, because it made its one request already;
  it re-runs the check as [go-auth-sessions.md](go-auth-sessions.md) *Re-resolving a
  long-lived connection* says, and [wasm-client.md](wasm-client.md) rule 6 closes it.
- **Machine tokens need no rule of their own.** They are rows with a `user_id`, so they
  cascade, and the next request presenting one gets the `401` that
  [go-auth-sessions.md](go-auth-sessions.md) rule 6 already requires.
- **Without this the reader gets a signed-in shell full of 404s**, because every store
  method answers `domain.ErrNotFound` for an actor who no longer exists. That is the
  visible half. The half that makes it tier 1 is the shared rows: they carry no actor
  predicate, so a deleted account keeps reading them until its session expires.
- **A user id is never handed out twice.** Resolving to a row does not survive a reused
  id: the old session then resolves to the next person's row, and that person's account
  is theirs. `rand.Text()` never repeats, and every snippet here assumes it. An
  `INTEGER PRIMARY KEY` repeats: bare, the moment the newest account is deleted; with
  `AUTOINCREMENT`, the moment the table is rebuilt. Do not key `users` on one.

## The bytes are not in the transaction

A blob is a row and needs nothing here. **Bytes in a directory are not**, so:

- **Collect the stored names inside the transaction, before the delete.** After it commits
  there is no row left to say which files were theirs.
- **Commit, then unlink.** Bytes first is a rolled-back transaction pointing rows at files
  that are gone — the same order, for the same reason, as
  [go-file-uploads.md](go-file-uploads.md) *Where the bytes live*.
- **The janitor is the backstop, not the plan.** Files with no row are already swept
  ([go-file-uploads.md](go-file-uploads.md) *Where the bytes live*); a delete that leans on the sweep leaves
  a stranger's bytes on disk until it next runs.

## Queued mail holds an address

An outbox row carries an address, which is the person's data sitting outside `users`. Give
it a nullable, indexed `user_id REFERENCES users(id) ON DELETE CASCADE` — nullable because
an invitation goes to somebody who is not a user yet — and the delete reaches it.

**It does not reach a row queued before the person had an account:** `user_id` is NULL
there. So the deleting transaction also deletes the outbox rows that have no `user_id`
and carry the account's address — the one delete the schema cannot declare.

**So there is no goodbye message.** Queued before the delete, an unsent one goes with
the account, whichever transaction queued it; queued after, it is one more row holding
the address of an account that is gone. And a delete that waits for the send waits on a
relay. The page that confirms the delete is the goodbye.

## Deleting is a write

[go-authorization.md](go-authorization.md) rules it whole — the actor from the session and
never the form, the predicate in the statement, `RowsAffected` checked, and somebody else's
account answering exactly like one that was never there. Three things it adds:

- **The route is a POST behind a confirmation the server can check** — a page that asks
  them to type the account name, which is a second request with something in it to verify.
  `hx-confirm` is enough for a revoke somebody can redo; for this it is a dialog htmx
  draws, so with htmx switched off there is no confirmation at all, and there was never
  anything on the wire for the server to check either way.
- **Deleting your own account asks for the password again.** A session found unlocked is
  otherwise enough to erase somebody. That is a password check: its `DELETE` names the counter
  its request loaded, and it is rate limited like the login
  ([go-auth-sessions.md](go-auth-sessions.md) rule 1, *Rate limiting auth endpoints*),
  or the unlocked session is also a way to guess the password.
- **A restore is out of the binary's hands.** The rows come back with the backup, so the
  retention window is what makes a delete final; that window lives in the operations
  repository, and the README says which one applies. **Snapshots this binary wrote are
  in its hands:** each `VACUUM INTO` file of [go-sqlite.md](go-sqlite.md) holds everyone
  deleted since. The project picks how many it keeps and names that number in its
  README, and the ticker that writes one deletes the rest.

## Testing

**The all-tables test is the one that matters,** because the defect is a table added a year
from now with no `REFERENCES` clause:

```go
// Reading the schema at runtime is the whole point: a table created next year is
// in this test the day it exists. columns answers every column whatever its type:
// VARCHAR(26), or no type at all, holds an id as well as TEXT does.
for _, table := range tableNames(t, db) {
	for _, col := range columns(t, db, table) {
		var n int
		// Identifiers cannot be bound, so they are quoted from sqlite_master —
		// never from anything a request touched.
		q := fmt.Sprintf(`SELECT count(*) FROM %q WHERE %q = ?`, table, col)
		if err := db.QueryRowContext(t.Context(), q, deletedID).Scan(&n); err != nil {
			t.Fatal(err)
		}
		if n != 0 {
			t.Errorf("%s.%s still holds the deleted user in %d row(s)", table, col, n)
		}
	}
}
```

Seed one row for the user in every table the app writes before deleting, or the test proves
only that empty tables are empty.

**It finds references, not copies**, and that is its limit. A row holding somebody's data
under another name — an address in an outbox, a display name copied at write time —
carries no id for the sweep to match, so it stays green while the data stays. Name those
columns and assert on them by value. The session table is invisible too: its id sits
inside an opaque payload rather than a column, which is what the next test is for. And no query sees what SQLite leaves in the file:
with `secure_delete` off, the driver's default, a deleted row's bytes stay readable
there until the page is reused. A snapshot written after the delete holds none of them.

- **The signed-out test.** A request carrying the deleted user's cookie gets the sign-in
  page — not a 500, and not a rendered page.
- **The two-user delete.** Bob deletes Alice's file id, gets the ordinary answer for a
  row that never existed, and the file is still there
  ([go-file-uploads.md](go-file-uploads.md) *Testing*).
- **The refusing table.** With an invoice outstanding, the delete answers the domain
  sentinel and the account still exists afterwards.

## Anti-patterns

- ❌ A `deleted_at` column called a delete. Soft delete is a filter every future query has
  to remember, and the data is still there. A project may want one; it MUST NOT then tell
  anybody their data is gone.
- ❌ Deleting table by table in a handler, or a `DELETE` loop over a list of table names.
- ❌ `ON DELETE CASCADE` on a shared row to make an error go away. That deletes the room
  because its creator left.
- ❌ A GET link that deletes.
- ❌ Keeping "just the email" of a deleted account for a mailing list. That is the one
  field they asked you to lose.

## Facts verified (2026-11-10)

- Foreign keys are off by default and enabled per connection; `ON DELETE` actions are
  enforcement, so they do nothing without the pragma:
  https://www.sqlite.org/foreignkeys.html
- RESTRICT "happens as soon as the field is updated — not at the end of the current
  statement as it would with an immediate constraint":
  https://www.sqlite.org/foreignkeys.html#fk_actions
- Child key indices are "not required … but they are almost always beneficial"; without
  one the parent delete's lookup is "forced to do a linear scan of the entire child
  table":
  https://www.sqlite.org/foreignkeys.html#fk_indexes
- Foreign key actions count as trigger programs against `SQLITE_MAX_TRIGGER_DEPTH`, so
  cascades are recursive and bounded: https://www.sqlite.org/foreignkeys.html#fk_unsupported
- `DROP TABLE` "performs an implicit DELETE FROM command before removing the table", and
  that implicit delete "does cause any configured foreign key actions to take place":
  https://www.sqlite.org/lang_droptable.html
- `PRAGMA foreign_keys` "is a no-op within a transaction; foreign key constraint
  enforcement may only be enabled or disabled when there is no pending BEGIN or SAVEPOINT":
  https://www.sqlite.org/pragma.html#pragma_foreign_keys
