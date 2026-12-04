# Pattern: File Uploads (Go)

**Tier 1** (safety — never waived) · Last verified: 2026-09-08

Refusing the client's filename and the client's content type, deciding the type by
sniffing the bytes, serving every file through a handler rather than a file server, the
`Content-Disposition` default, keeping the boost off every link to a file, and the janitor's two limits are tier 1.
Rule 1 below and where the bytes live are tier 2: getting either wrong loses a field or
leaves garbage, and neither hands anything over.

[go-authorization.md](go-authorization.md) rules rows. **A file is a row and a URL, and
the URL is where those rules stop applying.** A static file server has no actor to name,
and a browser handed the wrong content type runs what it was sent. Both failures pass
every other box in the checklist.

## Taking the bytes

An outer cap cannot be raised downstream ([go-http-server.md](go-http-server.md) rule 6),
so this middleware line **replaces** `http.MaxBytesHandler(mux, 1<<20)`, never sits beside
it, and every other route keeps 1 MiB:
`limit := int64(1<<20); if r.URL.Path == "/upload" { limit = 32<<20 }; r.Body = http.MaxBytesReader(w, r.Body, limit)`.

**`ReadTimeout` is the other half of the cap.** The whole body must arrive inside the
server's 10 s ([go-http-server.md](go-http-server.md)), and 32 MiB in 10 s is ~27 Mbit/s
of sustained *uplink*. The read then fails mid-body, the handler
gets a plain `i/o timeout` instead of `*http.MaxBytesError`, and the 413 below never runs.
Raise `ReadTimeout` with the cap, and `WriteTimeout` by the same amount
([go-http-client.md](go-http-client.md): the body is spending that one too). Once
`WriteTimeout` passes 50 s, give the upload form an htmx timeout at least 10 s above it
(`hx-config="timeout:100s"` for 90 s): htmx gives up at 60 s, and its clock starts
before the server's ([stack/htmx.md](../stack/htmx.md) rule 7).

```go
// ParseForm first: for a urlencoded body ParseMultipartForm drops the error its
// own ParseForm hit. Then ParseMultipartForm — see rule 1 below. Its argument is how
// much to keep in memory before the rest spills into os.TempDir(); passing the
// cap itself means nothing ever spills, so there is no temp file to get wrong.
if err := cmp.Or(r.ParseForm(), r.ParseMultipartForm(maxUpload)); err != nil && !errors.Is(err, http.ErrNotMultipart) {
	status := http.StatusBadRequest
	if _, ok := errors.AsType[*http.MaxBytesError](err); ok {
		status = http.StatusRequestEntityTooLarge // the route's own cap
	}
	a.clientError(w, r, status)
	return
}

f, fh, err := r.FormFile("file")
// Two ways to have sent nothing, and both are ordinary: a multipart form with
// the field left empty, and a plain urlencoded post with no file part at all.
// Neither is an error, and the message posts without an attachment.
if errors.Is(err, http.ErrMissingFile) || errors.Is(err, http.ErrNotMultipart) {
	a.post(w, r, form, nil, nil)
	return
}
if err != nil {
	a.serverError(w, r, err)
	return
}
defer f.Close()

// Neither of the two things the browser said is read. fh.Header's Content-Type
// is its claim about a file somebody picked on their own machine; fh.Filename
// is their text, kept for the download header and nothing else. The bytes
// decide, and the stored name is generated.
bs, err := io.ReadAll(f) // bounded by the route's cap, which already answered 413 above
if err != nil {
	a.serverError(w, r, err)
	return
}
kind := http.DetectContentType(bs)
if !allowedUpload[kind] { // an exact set — never a prefix test on "image/"
	form.Check(false, "file", "Attach a picture, a PDF, or a text file.")
	a.renderInvalid(w, r, form)
	return
}
att := newAttachment(rand.Text(), actor, cleanName(fh.Filename), kind, int64(len(bs)))
a.post(w, r, form, att, bs)
```

⚠️ **Reading it all is why there is no seek here.** Sniff off a stream and store what is
left, and every file bigger than 512 bytes arrives missing its head. It also holds an upload
in memory several times over — the parsed form, this read, the write: one of 32 MiB
peaked the process at 143 MiB, and `GOMEMLIMIT` does not cap that
([go-performance.md](go-performance.md)).

The rules behind it — all MUST:

1. **`ParseForm` is not enough on a route that takes a file.** On a multipart request it
   leaves `PostForm` non-nil and empty, so every `PostFormValue` after it answers `""` —
   the field is on the wire and gone in Go, with no error anywhere. Call
   `ParseMultipartForm`, and read its `http.ErrNotMultipart` as "a plain form post".
   `FormFile` answers the same way, so `ErrMissingFile` and `ErrNotMultipart` both mean
   nothing was attached. **The form says `enctype="multipart/form-data"`:** without it
   the browser posts urlencoded, and the message posts without its file and no error.
2. **The stored name is generated, never derived from the client's.** A generated id, or
   the row's own id. `filepath.Base` is not a fix: it knows the separator this process
   runs on, and a browser on Windows sends the other one. Keep the original in a column,
   cleaned of control characters, for the download header and nothing else.
3. **The type is what the bytes say.** `http.DetectContentType` reads at most 512 bytes,
   always answers, and falls back to `application/octet-stream`. Store its answer; that
   stored string is what the download sends back. For text the answer carries the
   charset — `text/plain; charset=utf-8` — and that whole string is the allowlist's entry.
4. **The allowlist is an exact set of types the app accepts.** A prefix test on `image/`
   admits every type a future sniffer learns. **SVG is never on it** — an SVG is a
   document that can carry script, and Go's sniffer does not classify it as an image, so
   an exact image allowlist already excludes it.
5. **A refused upload re-renders the form** with the error, like any other invalid POST
   ([go-forms-validation.md](go-forms-validation.md)). Over the cap answers 413.
6. **The row records who uploaded it, the stored name, the original name, the sniffed
   type, the size, and when.** The uploader column is what lets
   [go-authorization.md](go-authorization.md) rule any of this; the timestamp is what
   `http.ServeContent` sends as `Last-Modified`.

## Where the bytes live

Two answers, decided per route by the table's last row and written in the README:

| | Bytes in a SQLite `BLOB` | Bytes in a directory |
|---|---|---|
| **Backups** | The backup you already have covers them. | The backup ([go-sqlite.md](go-sqlite.md) *Backups*) MUST copy this directory off the box too, and its restore opens a file: `VACUUM INTO` and the WAL miss it. |
| **Atomicity** | The row and the bytes commit together. | Two writes that can disagree — hence the delete order below. |
| **Good for** | What fits the blanket 1 MiB cap. | Any route that raised its cap. |

Bytes on disk go through one `*os.Root` the store holds, on a directory of its own beside
the database — `Create`, `Rename`, `Open`, `Remove`, never a joined path. `os.Root` opens each path element against a held directory
descriptor, so a name that climbs out with `..` or through a symlink is refused by the
`openat` itself instead of by a check somebody has to remember. The janitor and the deletion path both
join a database string to a directory. Writes still go to
a temp file in the **same directory** and are renamed into place — `os.Rename` is atomic
within a filesystem and fails across one.

**A blob needs no delete order and no sweeper:** the row *is* the bytes.

**On disk, delete the row first and the bytes second.** A row whose bytes are gone is a
broken download the reader sees; bytes whose row is gone are garbage nobody sees. Only one
of those is safe to have, so a janitor sweeps files that have no row
([go-background-work.md](go-background-work.md)). **Its two limits are tier 1:** that
directory and no other — beside the database it unlinks the database — and no file
younger than an hour: a file waits for its row's commit behind the single writer.

**Deleting the person who uploaded them keeps that order and adds a step**, because the
cascade takes the row away before you can ask it which files were theirs: the names are
collected first ([go-data-deletion.md](go-data-deletion.md)).

## Serving them back

**Every download goes through a handler.** Never `http.FileServer` over the upload
directory: it names no actor, and it types files by extension.

```go
// Files are owned in this app, so the row is fetched with the actor in the
// query, exactly like any other owned row — that query is the whole access
// control, and the filename is not part of it. Shared files: see below.
file, content, err := a.files.Open(r.Context(), actor, r.PathValue("id"))
if errors.Is(err, domain.ErrNotFound) { // a stranger's file and a missing one, alike
	a.clientError(w, r, http.StatusNotFound)
	return
}
if err != nil {
	a.serverError(w, r, err)
	return
}
defer content.Close()

w.Header().Set("Content-Type", file.Kind) // sniffed at upload, never the extension
// Never stored: or Back shows an owned file after sign-out, with no request made.
w.Header().Set("Cache-Control", "no-store")
if !inlineOK[file.Kind] {
	// FormatMediaType quotes the name and RFC 2231-encodes a non-ASCII one. A
	// raw filename here is header injection, and it breaks the first download
	// of a file called `report "final".pdf`.
	w.Header().Set("Content-Disposition",
		mime.FormatMediaType("attachment", map[string]string{"filename": file.Name}))
}
// ServeContent deduces a type from the name only when Content-Type is unset,
// so the name is empty here: an extension must never overrule the sniffed type.
http.ServeContent(w, r, "", file.UploadedAt, content)
```

- **`inlineOK` is shorter than the upload allowlist.** Only the types the app renders in
  its own pages — the images in an `<img>` — are served inline. Everything else is an
  attachment, so a browser that would have rendered it downloads it instead.
- **A link to a file carries `hx-boost="false"`** ([stack/htmx.md](../stack/htmx.md)
  rule 8). Boosted, htmx fetches the file, parses
  its bytes as HTML whatever their type, and acts on every htmx attribute in them: a
  stranger's upload holding `<form hx-post="/…" hx-trigger="load">` posts as whoever
  clicks, from the same origin, and neither the CSP nor `nosniff` stops it. Opted out, the
  browser follows the link itself: an attachment downloads, a picture opens in the tab,
  and a lapsed session reaches the sign-in page. Not `download`: with a lapsed session the
  browser saves the sign-in page as the file, and for a missing file it cancels, does
  nothing, or (WebKit) saves the 404 page — it never shows it.
- **`X-Content-Type-Options: nosniff` is what makes the stored type binding**, and
  `secureHeaders` already sends it on every response
  ([security-headers.md](security-headers.md)). Without it a browser may sniff its way
  past the type you chose.
- **`http.ServeContent` gives range requests for free.** The store returns the row and a
  `ReadSeekCloser` beside it.

**When the file is not owned, say so — and keep the rest.** An attachment in a room
everyone may read has no actor predicate, and that is correct:
[go-authorization.md](go-authorization.md) *Say which rows are shared* covers it, and a
file inherits the answer of the row it hangs on. Two things do not change. It is still a
handler and never a file server. And **deleting is not reading**: the actor comes back for
that, in the `WHERE` clause, so somebody else's file answers like one that never existed.

## If the app decodes an image

Decode dimensions before pixels. `image.DecodeConfig` reads the header only, so a
64000×64000 PNG that would allocate gigabytes is refused for the cost of a few bytes.
Cap width times height, then decode. Only the stdlib decoders — an image library is a
parser written in C, run on a stranger's file.

## Testing

- **The two-user test, on whichever operation is owned**
  ([go-authorization.md](go-authorization.md)). Where files are owned outright, a second
  signed-in user asks for the first one's file id and gets 404. Where reading is shared,
  the test moves to the delete: the second user's delete answers exactly like a delete of
  a file that was never there, and the file is still there afterwards.
- **An upload that lies.** Post a file named `avatar.png`, declared `image/png`, whose
  bytes are `<svg onload=…>`. **Assert that it is never served as an image and never inline**,
  not that it is refused: an app whose allowlist has `text/plain; charset=utf-8` on it stores that file as text and
  hands it back as an attachment, which is safe, and an app without stores nothing.
  Both pass; "refused" only passes one of them. This is the test that proves the sniff
  is load-bearing, and it fails the day somebody trusts `fh.Header`.
- **A download of an allowed non-inline type** carries `Content-Disposition: attachment`.
- **A round trip is byte-identical**, for a file well over 512 bytes — the regression test
  for a sniff that ate the head.

## Anti-patterns

- ❌ `http.FileServer` or `http.Dir` over the upload directory. No actor, no type control,
  and path traversal is then one `filepath.Join` away.
- ❌ Trusting `fh.Header.Get("Content-Type")` or the extension. Both are the client's.
- ❌ An unguessable filename as the permission. A file URL travels further than a row id:
  it lands in `<img src>`, in referrer headers, and in whatever the reader pastes.
- ❌ Serving user files from the app's origin as `text/html` or `image/svg+xml`. That is
  same-origin script, and the session cookie is right there.
- ❌ Resizing or transcoding with ImageMagick, or any CGO image library. `CGO_ENABLED=0`
  is the project's build; a media pipeline is a different shape of application.

## Facts verified (2026-09-05)

- htmx 4.0.0 aborts a request after `defaultTimeout`, 60000 ms, unless `hx-config` sets
  `timeout` (checked 2026-10-27): `dist/htmx.js` in the npm tarball, the `config` block
  and `#initTimeout`.
- `DetectContentType` "considers at most the first 512 bytes" and returns
  `application/octet-stream` when it cannot decide:
  https://pkg.go.dev/net/http#DetectContentType
- Go's sniffing table has signatures for GIF, PNG, JPEG, WEBP, BMP and ICO, and none for
  SVG: https://mimesniff.spec.whatwg.org/#matching-an-image-type-pattern
- `ServeContent` uses the name to deduce a type only "if the response's Content-Type
  header is not set": https://pkg.go.dev/net/http#ServeContent
- The server removes multipart temp files after the handler returns —
  `finishRequest` calls `MultipartForm.RemoveAll`:
  https://cs.opensource.google/go/go/+/refs/tags/go1.27.1:src/net/http/server.go
- `mime.FormatMediaType` quotes parameter values and encodes non-ASCII ones per RFC 2231:
  https://pkg.go.dev/mime#FormatMediaType
- `ParseForm` on a multipart body reads nothing and leaves `PostForm` non-nil and empty
  — `parsePostForm`'s multipart case is empty, and `PostFormValue` then skips
  `ParseMultipartForm` because `PostForm != nil`:
  https://cs.opensource.google/go/go/+/refs/tags/go1.27.1:src/net/http/request.go
