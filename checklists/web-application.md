# Web Application — Triggers and Definition of Done

**Last verified: 2026-09-05**

One topic per section: **the moment it fires, the document that rules it, and what done
looks like.** Read a section before you write the thing it covers; walk its boxes before
you call it done. Paths are from the repository root.

Every unchecked box is either fixed or waived on the record — the format is in `README.md`
*Which rules can be waived*. **Tier 1 is decided by what a rule protects, not by which
section it landed in**: a section's heading, a group's lead line, or the box itself says
so. No waiver for any of those; there is a fix.

## Every web application

- [ ] `go.mod` says `go 1.27`, matching `VERSIONS.md`, and has no `toolchain` line
- [ ] The vendored htmx is 4.0.2, matching `VERSIONS.md`
- [ ] No dependency outside `stack/go.md`'s approved list, or the README justifies it
- [ ] Zero hand-written JavaScript, but `patterns/wasm-client.md`'s loader
- [ ] htmx is the only `<script>`, but that pattern's two
- [ ] No service worker registered
- [ ] No CSS, font, icon, or script loaded from a third-party origin
- [ ] `make build` builds one static binary
- [ ] `internal/` holds the code, by feature (`patterns/go-project-layout.md`)
- [ ] `domain` imports neither `app` nor `store`
- [ ] The binary never serves TLS (`patterns/local-https.md`)
- [ ] Routes registered in one file
- [ ] Every mutation is a POST route, never PUT or DELETE, but a WebAssembly client's socket
- [ ] Server sets its four timeouts
- [ ] Server shuts down gracefully
- [ ] Valid HTML, spot-checked with the Nu validator
- [ ] Landmarks + heading hierarchy correct
- [ ] Every form control labeled
- [ ] Keyboard-only walkthrough succeeds
- [ ] Focus visible
- [ ] `lang` names the page's language
- [ ] README links to this baseline, https://github.com/andygeiss/baseline
- [ ] Any waived rule recorded in `README.md`'s six-field waiver format
- [ ] `SPEC.md` at the repo root, shaped by `README.md` *The task brief*
- **The brief:**
  - [ ] Every *done means* line is true
  - [ ] Nothing outside *guardrails* changed

### Security — tier 1

`patterns/security-headers.md`, `patterns/go-http-server.md` and `stack/htmx.md` rule 8 —
required reading, not a trigger.

- [ ] `secureHeaders` sends the full policy — CSP, HSTS, nosniff, referrer
- [ ] The test pinning all four is green
- [ ] CSP carries `img-src 'self' data:`
- [ ] No page, used once, prints a CSP violation in the console
- [ ] `http.CrossOriginProtection` wraps the mux (CSRF)
- [ ] No mutation is a GET route
- [ ] Request bodies capped at 1 MiB; an upload route sets its own cap
- [ ] All user input escaped via `html/template`
- [ ] No link or form is boosted unless its answer is a page
- [ ] `/debug/pprof` and `/healthz` on the localhost-only ops listener
- [ ] The ops listener is never proxied

## Naming a concept this project owns — a domain type, a route word, a UI label

`patterns/glossary.md` — the optional root `GLOSSARY.md`: one word per concept.

- **If the project keeps a `GLOSSARY.md`:**
  - [ ] The README links it
  - [ ] Every term is the word the code, the UI, and the URLs use
  - [ ] A `git grep` for each *Avoid* word finds no use of it for that concept, except where its entry says so
  - [ ] No term restates baseline or general-programming vocabulary

## Reading a flag, an environment variable, or a secret

`patterns/go-config.md` — the `Config` struct: flags over env over defaults.

- [ ] Parsed and validated in `main` before the DB opens or the listener binds
- [ ] `internal/` never reads the environment
- [ ] Settings that are only valid together are checked as a pair (rule 7)
- [ ] A secret arrives as a file, never as a flag value or an environment variable — tier 1
- [ ] A secret is its own type, and `Config.LogValue` allowlists the safe fields — tier 1
- [ ] `BASE_URL` and the sender address are checked at boot (rules 8 and 9) — tier 1
- [ ] `.env` is gitignored, by the commit whose `Makefile` first loads it (`stack/makefile.md` rule 6) — tier 1
- **If the repo has a `.env`:**
  - [ ] No gate reads it — `check`, `ci`, `test`
  - [ ] Production never uses it — tier 1

## Returning an error, or logging anything

`patterns/go-errors-logging.md` — wrapping, sentinels, and slog.

- [ ] Errors wrapped with `%w`
- [ ] Internal error text never rendered to the browser
- [ ] `log/slog` structured logging
- [ ] Nothing *Never log* names reaches a log — tier 1
- **Each step of a multi-dependency operation is marked required or enhancement:**
  - [ ] Every step carries one label or the other
  - [ ] The irreplaceable result is persisted before any enhancement runs
  - [ ] Enhancement failures log at `Warn` and still answer
  - [ ] A test proves each one degrades instead of failing

## Writing a comment, a README, a commit message, an error message, or a prompt

`STYLE.md` — point first, short sentences, plain words.

- [ ] Comments say *why*, not what
- [ ] Every startup and config error names the fix
- [ ] The README leads with the point
- [ ] Commits are semantic (`type(scope): subject`)
- [ ] Any LLM prompts follow `patterns/llm-prompting.md`

## Rendering a response — a full page or a fragment

`patterns/htmx-server-rendering.md` — which one to send, and how the shell composes.

- [ ] Every feature works with htmx disabled
- [ ] Navigation-like htmx GETs use `hx-push-url`; back button behaves
- [ ] Requests >100 ms show an indicator, except a background poll
- [ ] Destructive actions have `hx-confirm`
- [ ] Dual-mode responses send `Vary: HX-Request-Type`
- [ ] The fragment-or-full-page test is one named function
- [ ] The layout's htmx lines are intact
- [ ] Dual-mode handlers tested with and without `HX-Request-Type: partial`

## Showing a time or a date

`patterns/time-and-dates.md` — the zone the server picks, and formatting in the handler.

- [ ] The project's zone answer is named in the README
- [ ] Formatting happens in the handler, never in a template
- [ ] Every `Format` call names a zone — `time.Local` appears nowhere
- [ ] `time/tzdata` is imported, and every configured zone loads at boot
- [ ] Every rendered moment carries `<time datetime>` with the UTC value

## Writing any CSS at all

`stack/css.md`, then `patterns/css-tokens.md` — the layers and the allowed features, then
the tokens layer and dark mode.

- [ ] CSS in cascade layers
- [ ] No `!important` outside `utilities`
- [ ] Contrast ≥ 4.5:1

## Laying out a page or a component

`patterns/css-layout.md` — mobile-first grid, container queries, bottom nav.

- [ ] Layout media queries are `min-width` only, and page-level only
- [ ] Components adapt via container queries
- [ ] Every list that drops its markers carries `role="list"`
- [ ] Works at 320 px width
- [ ] Works at 200% zoom
- **Any bottom navigation:**
  - [ ] Every destination keeps its word under the icon
  - [ ] At most five of them
  - [ ] Targets ≥ 3.5rem
  - [ ] The current one marked by color *and* weight, plus `aria-current="page"`
  - [ ] The bar opaque and clear of `env(safe-area-inset-bottom)`

## Writing the first line of `app.css`

`patterns/design-system.md` — the root `DESIGN.md`, lockstep with the stylesheet.

- [ ] It sits at the repo root
- [ ] Every CSS value in it is character-identical to `app.css`
- [ ] Measured contrast recorded

## Choosing how surfaces look

`patterns/css-surfaces.md` — minimal (the default), neumorphic, or glass.

- [ ] One surface style, named in `DESIGN.md`
- [ ] Form controls keep a ≥ 3:1 `--color-border` boundary in every style
- [ ] Glass panels sit on the page ground only, alpha at the 80% floor

## Sizing text, or adding a web font

`patterns/css-typography.md` — the type scale, and how to self-host a font.

- [ ] No root `font-size` override
- [ ] Sizes in `rem`/`em`, with a `rem` term in every `clamp()`
- [ ] `font: inherit` on form controls
- **Any web font:**
  - [ ] Self-hosted WOFF2, variable, one file per style
  - [ ] `font-display: optional`
  - [ ] Versioned by filename
  - [ ] Preloaded with `crossorigin`, and no `?v=` on either URL
  - [ ] `.woff2` MIME registered at boot

## Adding an icon

`patterns/css-icons.md` — CSS masks tinted by `currentColor`.

- [ ] CSS masks painted with `currentColor`
- [ ] `aria-hidden` on every icon
- [ ] Accessible name on the control
- [ ] No icon font, and no meaning carried by icon alone

## Animating or transitioning anything

`patterns/css-motion.md` — motion as feedback, and reduced motion.

- [ ] Transition properties listed explicitly, never `all`
- [ ] Paint and compositor properties only
- [ ] One-shot durations from the two motion tokens
- [ ] No poll or rapid-fire swap sets `transition:true`
- [ ] The view-transition kill switch is in `utilities`
- [ ] `prefers-reduced-motion` respected

## Storing anything

`patterns/go-sqlite.md` — pragmas, pools, migrations, backups.

- [ ] Pragmas: WAL, `busy_timeout`, `synchronous(NORMAL)`, `foreign_keys(1)` — tier 1
- [ ] Path made a file name — tier 1
- [ ] `sqlite.StrictPragmas(true)`
- [ ] SQL only via parameterized queries — tier 1
- **Two pools:**
  - [ ] Reads pooled
  - [ ] Writes on a single connection: `SetMaxOpenConns(1)` + `_txlock=immediate` — tier 1
- [ ] Migrations embedded and forward-only
- [ ] Migrations applied at boot inside a transaction
- [ ] No migration drops a table a foreign key names (`patterns/go-data-deletion.md` rule 6) — tier 1
- [ ] `newTestDB` fails a test that leaves a pool in use (rule 8) — tier 1
- [ ] The off-box question is answered on purpose, upload directory included, with the matching row running
- [ ] Snapshots the binary writes are pruned to the number the README names (`patterns/go-data-deletion.md`)
- [ ] **The restore rehearsed once**

## Adding users, login, or passwords — tier 1

`patterns/go-auth-sessions.md` — sessions, hashing, renewal.

- **Session cookies:**
  - [ ] `HttpOnly` and `SameSite=Lax` always
  - [ ] `Secure` tied to `ENV`, so production sets it and dev does not
  - [ ] `RenewToken` on login and on password change
  - [ ] `Destroy` on logout
- [ ] The token is hashed in the store, which keeps its two MUSTs
- [ ] A password change asks for the current one, and ends and writes as *Login / logout flow* rule 1 says
- [ ] Changing where reset links go asks for the password; its write names the counter
- [ ] A reset keeps every condition of *Password reset*
- [ ] Auth endpoints rate limited per client IP after `Unmap`, IPv6 by its /64
- [ ] No enumeration: login, reset, and registration by email
- [ ] Passwords (if any) hashed with argon2id (OWASP params, PHC-encoded)

## Letting a program sign in — a CLI, a script — tier 1

`patterns/go-auth-sessions.md` §Machine tokens — a bearer token, hashed at rest.

- [ ] Made by `rand.Text()`
- [ ] Only its SHA-256 stored
- [ ] Created after the password is asked for, shown once
- [ ] Read from `Authorization: Bearer`, never from the query string
- [ ] Deleted on revoke or password reset
- [ ] One function resolves either credential to the user row; a refused token answers 401
- [ ] A token acts as its user, never wider (`patterns/go-authorization.md`)

## Reading or writing a row somebody owns, or any row behind a sign-in — tier 1

`patterns/go-authorization.md` — the actor in the signature, the predicate in the SQL.

- [ ] Every store method touching an owned row takes the actor as a parameter
- [ ] Ownership is a predicate in the SQL, never a comparison in Go (a membership held only in memory: rule 6)
- [ ] The actor comes from the session, never the request
- [ ] Somebody else's row and a row that never existed answer identically
- [ ] No route answers 403 for a row, only for a route the actor may never use
- [ ] Lists, counts, and aggregates carry the same predicate
- [ ] Writes prove ownership or membership in their own statement and check `RowsAffected` (a membership held only in memory: rule 6)
- [ ] A route's protection is not optional where it is registered
- [ ] The rows nobody owns are named in `README.md` — tier 2
- [ ] The two-user test covers every handler that touches an owned row
- [ ] A socket write under a membership is tested with a non-member and a removed member (*Testing*)

## Accepting a form POST

`patterns/go-forms-validation.md` — validator, 422 re-render, flash messages.

- [ ] Invalid form POSTs return 422 with values + errors re-rendered
- [ ] Each field error tied to its control (`aria-describedby` + `aria-invalid`)

## Taking a file from a user — an upload, an attachment, an avatar — tier 1

`patterns/go-file-uploads.md` — the generated name, the sniffed type, and serving it back.

- [ ] The route's cap replaces the blanket `MaxBytesHandler`; the 1 MiB default never widens
- [ ] The stored name is generated; the client's filename is data, never a path
- [ ] The type is `http.DetectContentType`'s answer, checked against an exact allowlist
- [ ] Downloads go through a handler, never a file server
- [ ] Anything not rendered inline is sent `Content-Disposition: attachment`
- [ ] File links carry `hx-boost="false"`
- [ ] The janitor keeps its two limits
- [ ] The upload-that-lies test pins what those bytes are never served as

## Sending an email — a reset link, a verification, any notification

`patterns/go-email.md` — the port, the outbox, and the link that comes from `Config`.

- [ ] Every link is built from `cfg.BaseURL`, never from the request — tier 1
- [ ] Any header value holding CR or LF is refused — tier 1
- [ ] The log transport is refused in production — tier 1
- [ ] The message is queued in the causing transaction; a ticker sends it
- [ ] The response never changes with the send's outcome — tier 1
- [ ] The `Host: evil.example` test is green — tier 1

## Deleting a person, or anything they own — tier 1

`patterns/go-data-deletion.md` — what the delete reaches, and what stops authenticating.

- [ ] Every table with a column naming the person declares an `ON DELETE` action
- [ ] Each table's answer — erase, anonymize, refuse — is written where the shared rows are — tier 2
- [ ] The credential middleware loads the user row, so a deleted account is signed out
- [ ] A user id is never handed out twice
- [ ] Deleting the account asks for the password again
- [ ] That check is rate limited like the login
- [ ] Outbox rows carrying their address go with the account
- [ ] Bytes on disk are unlinked after the commit, from names collected inside it
- [ ] The all-tables test reads the schema at runtime and finds the id in no table

## Keeping a page current while the reader watches it

`patterns/htmx-live-updates.md` — polling with a cursor, the 204, and why not SSE.

- [ ] The cursor is a row id or a count, never a time, and the server advances it
- [ ] An empty poll answers 204
- [ ] Non-fragment requests get a 303
- [ ] The poll carries no indicator and no rate limit

## Showing a list longer than one page

`patterns/htmx-lists.md` — keyset over `OFFSET`, and the control that carries the cursor.

- [ ] The query is keyset, and its last sort term is unique
- [ ] An index covers the sort key
- [ ] The cursor rides in the query string, on an `<a href>` that works without htmx
- [ ] A filter or sort change drops the cursor
- [ ] Where the list also polls, the two cursors have different names

## Shipping a WebAssembly client — a game, a canvas redrawn every frame

`patterns/wasm-client.md` — the module, its scripts, and its socket. Choosing it is a
shape decision. The CSP, Origin, access, credential, handler-return, and message-size
boxes are tier 1.

- [ ] Under `web/static/js/`: htmx, an unedited `wasm_exec.js`, one loader, nothing else
- [ ] Both scripts load deferred in `<head>`, on the module's page only
- [ ] A link or form whose answer is that page carries `hx-boost="false"`
- [ ] The module stops once its canvas leaves the document, closes its socket on `pagehide`, and reloads on a persisted `pageshow`
- [ ] CSP adds `script-src 'self' 'wasm-unsafe-eval'` and nothing more
- [ ] Every recipe that runs `tinygo` names its version and `wasm-opt`'s, and refuses another
- [ ] A test recomputes each module's input digest and holds its `.build` to the Makefile
- [ ] `check` vets the browser packages under `GOOS=js GOARCH=wasm` and TinyGo's tags, failing closed on an empty list
- [ ] `check` holds each module to its size limit
- [ ] `deps_test.go` keeps `net/http`, `os/signal`, `golang.org/x/sync/...` out of the browser packages
- **The socket, `GET /ws`** — a box that names a rule is checked against that rule:
  - [ ] Origin: the handshake refuses a missing one and a foreign one (rule 5)
  - [ ] Access: the socket makes or changes nothing that decides who passes a check (rule 6)
  - [ ] Credential: re-resolved as rule 6 says
  - [ ] Credential: the socket acts only under the handshake's credential, with the access its latest check returned (rule 6)
  - [ ] Credential: it acts on nothing while a check is due (rule 6)
  - [ ] Credential: it closes once it, its user, or its access is gone (rule 6)
  - [ ] Credential: it closes on a store error or a missed deadline (rule 6)
  - [ ] Handler return: right after the handshake (rule 8)
  - [ ] The socket's goroutine is tracked, counted before `Hijack` (rule 8)
  - [ ] Message size: a message and a control frame are capped as rule 7 says
  - [ ] Frames a second and the outbound queue are capped; past a cap the close code names it (1009, 1008, 1002, 1013)
  - [ ] Read and write deadlines set after `Hijack`, before the first read
  - [ ] Shutdown closes every socket with 1001, then waits, before the session store and database close

## Running work outside a request — a ticker, or work a request starts and leaves

`patterns/go-background-work.md` — the errgroup, the first tick, and the cancel.

- [ ] A ticker runs under the `errgroup` tied to the signal context, never a bare `go func()`
- [ ] It runs once before entering its ticker loop
- [ ] It treats `context.Canceled` at shutdown as normal
- [ ] Work that outlives its request takes `context.WithoutCancel` and a budget of its own
- [ ] Shutdown cancels it, and `main` waits after `g.Wait()`; `srv.Shutdown` does neither
- [ ] Losing it mid-flight costs nothing, or it is a durable queue instead
- [ ] Its registry drops finished entries when the next one starts, a few minutes after they end
- [ ] A reader gets a snapshot taken under the mutex, never the live state

## Depending on someone else's system

`patterns/go-ports-adapters.md` — the port, and the hand-written fake.

- [ ] The adapter sits in its own package
- [ ] It defines no port of its own
- [ ] It exposes domain methods instead of `*http.Response`
- [ ] It imports `internal/domain` and nothing else of yours
- [ ] Every port has a hand-written fake, never a mock
- [ ] Tests assert the outcome, not call counts or call order

## Calling an external API over HTTP

`patterns/go-http-client.md` — timeouts, retries, body limits.

- [ ] Uses an injected client with a timeout, never `http.DefaultClient`
- [ ] Never sets `InsecureSkipVerify` — tier 1
- [ ] Checks `resp.StatusCode`
- [ ] Caps the body it reads
- [ ] Nothing calls a remote system at boot
- **The timeout ladder holds:**
  - [ ] Any handler that waits on another system sets its own `context.WithTimeout` — the budget
  - [ ] `WriteTimeout` sits above `ReadTimeout` plus the budget
  - [ ] Every outbound `Client.Timeout` and `ResponseHeaderTimeout` sits at or above the budget

## Adding an AI capability — a model that answers, summarises, extracts, or classifies

`patterns/go-llm-adapter.md` — the port, and refusals as sentinels.

- [ ] The `claude-api` skill was loaded before the request was written
- [ ] The prompt and the conversation shape live in `domain`
- [ ] A refusal is a domain sentinel — read **before** the text, or watched beside it on a stream
- [ ] Where it streams, the port takes a callback whose doc comment still names the refusal
- [ ] The app still starts with an empty environment
- [ ] Boot never calls the model
- **Its tests:**
  - [ ] The **request** is pinned against `httptest` — model, thinking setting, effort, token ceiling, headers
  - [ ] The refusal translation is pinned
  - [ ] No test asserts on model output
  - [ ] No test calls the live API

## Writing or tuning a prompt, or reading what a model wrote back

`patterns/llm-prompting.md` — the thinking and effort settings, and leaked reasoning.

- [ ] The thinking/effort setting is explicit
- [ ] The token ceiling covers thinking plus answer
- [ ] No "do not think" instruction anywhere in the prompt
- [ ] The visible answer was read: no reasoning leaked into it

## Writing a test

`patterns/go-testing.md` — what to test, and what never to fake.

- [ ] `go test -race -shuffle=on ./...` passes
- [ ] Every domain rule and edge case covered
- [ ] Each handler: happy path + error paths, via `httptest` against real routes
- [ ] Detached work is waited on, never slept on, and a `synctest` test proves the counter
- [ ] No test sends a request off this machine — tier 1

## Making the app installable

`patterns/pwa.md` — manifest, icons, and no service worker.

- [ ] Manifest, all four icons, and head lines in place
- [ ] `.webmanifest` MIME registered at boot
- [ ] Manifest colors, `theme-color` metas, and the maskable icon's pad are the current `--color-bg`, converted

## Building anything a browser allows only over HTTPS — camera, microphone, geolocation, notifications, passkeys, install — or trying the app on a phone

`patterns/local-https.md` — `Caddyfile.lan` in front, and trusting its root on the device.

- [ ] `Caddyfile.lan` is its own file, not an edited copy of the deployment's
- [ ] Nothing that ships reads it
- [ ] The root certificate and its key were never committed
- [ ] The authority stays on the machine that made it
- [ ] The README says the project opts in, next to how to run it

## Setting up the repo's commands or CI

`stack/makefile.md`, then `operations/ci.md` — the Makefile is the gate.

- [ ] `Makefile` at the repo root is `stack/makefile.md`'s, differing only as its rules 1, 3 and 5 allow
- [ ] Targets alphabetical
- [ ] `check` named as `.DEFAULT_GOAL`
- [ ] `make check` is green
- [ ] `make ci` is green on the commit being pushed, its `go version` line at the pin or a later patch — tier 1 for a security pin
- [ ] Nothing under `.github/workflows/`
- [ ] No `.github/dependabot.yml`
- [ ] No `export-ignore` in `.gitattributes`
- **If the project has OS-specific files (`//go:build <os>`, or a `_<os>.go` file name):**
  - [ ] `GOOS=<os> go vet ./...` passed for each such OS before the push (js/wasm: `patterns/wasm-client.md` rule 3's `check` line)
- **If a file carries a custom build tag, not a GOOS/GOARCH (`//go:build <tag>`, but not `ignore` or `unix`):**
  - [ ] `check` has a `go vet -tags <tag> ./...` line for each tag set (TinyGo's: `$(WASM_TAGS)`, `stack/makefile.md` rule 1)
- **If a recipe runs a tool whose output is committed or flashed (generated code, a module) — not `go build`, not a formatter:**
  - [ ] It names an exact version, never `@latest`, and checks it first (`stack/makefile.md` rule 4)

## Configuring the build, or serving a static asset

`patterns/go-performance.md` — GOMEMLIMIT, cache headers, version busting.

- [ ] `GOMEMLIMIT` set by the deployment
- [ ] Static assets served `immutable`, busted by `?v=`; fonts and manifest icons version by filename
- [ ] The buster is that document's three-case reader, never a constant

## Shipping it

`operations/web-application.md` — the deployment contract.

- **The binary meets the contract:**
  - [ ] Two listeners
  - [ ] stdout logs
  - [ ] SIGTERM shutdown
  - [ ] State under `DATABASE_URL`
  - [ ] Secrets from `CREDENTIALS_DIRECTORY`
- [ ] It starts with an empty environment on `127.0.0.1:8080`
- **The version** (`debug.ReadBuildInfo`):
  - [ ] It appears in `/healthz` and the boot log
  - [ ] It is the git tag, not the commit id or the per-boot id
  - [ ] Not a pseudo-version off an older major — past v1 the module path carries `/vN`
- **In front of the app:**
  - [ ] The deployment sets `ENV=prod` and `BASE_URL` — tier 1
  - [ ] TLS terminates there
  - [ ] The app is reachable from nothing else
  - [ ] The proxy discards the client's `X-Forwarded-For` and writes its own
- [ ] Deployed and rolled back at least once by the operations runbook
