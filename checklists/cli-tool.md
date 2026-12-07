# CLI Tool — Triggers and Definition of Done

**Last verified: 2026-09-08**

One topic per section: **the moment it fires, the document that rules it, and what done
looks like.** Read a section before you write the thing it covers; walk its boxes before
you call the work complete. A section with no box is the honest answer where the document
rules something no milestone can verify. Paths are from the repository root.

Every unchecked box is either fixed or waived on the record — the waiver format lives in
`README.md` under *Which rules can be waived*. **Tier 1 is decided by what a rule
protects, not by which section it landed in**: a section's heading, a group's lead line,
or the box itself says so. There is no waiver for any of them; there is a fix.

## Every CLI tool

No trigger: these fire for every tool. The `run()` pattern and the command-line contract
are ruled by `patterns/go-cli.md`, which is required reading.

- [ ] `go.mod` says `go 1.27`, matching `VERSIONS.md`, and has no `toolchain` line
- [ ] No `replace` directives on main — every gate passes with one, and `go install` refuses the module
- [ ] No dependencies outside the approved list in `stack/go.md`, or each extra one is justified in the README
- [ ] Flags via stdlib `flag` only — no cobra, viper, or urfave
- [ ] Single static binary builds: `CGO_ENABLED=0 go build .` (or `./cmd/...` in a multi-binary module)
- [ ] `main` package at module root — `cmd/<name>/` only when the module ships several binaries
- [ ] Logic in `internal/`
- [ ] The binary's name is free: `command -v <name>` finds nothing on a stock macOS and Linux box (`project-types/cli-tool.md`)
- [ ] `run(ctx, args, stdout, stderr)` pattern, plus a `stdin io.Reader` where the tool reads stdin
- [ ] `os.Exit` in `main` only
- [ ] Every failure of the work itself surfaces as `tool: <cause>` on stderr
- [ ] Ctrl-C/SIGTERM cancels the context; the second ends a tool that reads stdin or shuts down slowly: `go func() { <-ctx.Done(); stop() }()`
- [ ] In-flight work finishes or rolls back
- [ ] Interrupted runs exit non-zero
- [ ] Partial work is safe: units of work atomic (transaction, or temp file synced then renamed) or reruns idempotent — tier 1
- [ ] README links to this baseline, `https://github.com/andygeiss/baseline`
- [ ] README shows the `go install` line with its Go floor (`operations/cli-release.md`) + a 30-second usage example
- [ ] Any waived rule recorded in the format `README.md` *Which rules can be waived* defines
- [ ] `SPEC.md` at the repo root, shaped by `README.md` *The task brief*
- **The brief:**
  - [ ] Every *done means* line is true
  - [ ] Nothing outside *guardrails* changed

### The command-line contract

- [ ] stdout carries data only; diagnostics, progress, and usage go to stderr (`tool > out.txt 2>/dev/null` yields clean data)
- [ ] Exit codes: 0 success, 1 failure, 2 usage error
- [ ] `-h` prints usage and exits 0
- [ ] `-h` and the README document every flag and its env var default
- [ ] `version` subcommand or `-version` flag reports via `debug.ReadBuildInfo` (correct under both `go install @tag` and checkout builds)
- [ ] No prompts, no colors, no ANSI sequences
- [ ] Destructive actions require an explicit `-force`-style flag — tier 1
- **If `-json` exists:**
  - [ ] One object per line
  - [ ] Field names treated as API

## Naming a concept this tool owns — a domain type, a subcommand, a flag

`patterns/glossary.md` — the optional root `GLOSSARY.md`: one word per concept, the
runners-up under *Avoid*.

- **If the tool keeps a `GLOSSARY.md`:**
  - [ ] The README links it
  - [ ] Every term is the word the code, the subcommands, and the flags use
  - [ ] A `git grep` for each *Avoid* word finds no use of it for that concept, except where its entry says so
  - [ ] No term restates baseline or general-programming vocabulary

## Reading a flag, an environment variable, or a secret

`patterns/go-config.md` — flags over env over defaults, validated before any work starts;
§A CLI holds its secret differently.

- [ ] Config precedence is flags > env > defaults
- [ ] Config parsed and validated before any work starts
- [ ] A bad value exits 2 with one line, never a half-done run
- **Any secret (API token, key)** — §A CLI holds its secret differently and `patterns/go-cli.md` *Config precedence*, all tier 1:
  - [ ] It is read from a file a flag names, or its `$MYTOOL_…_FILE`
  - [ ] Its environment variable is documented as the leaky fallback
  - [ ] It is **never** taken from the command line
  - [ ] It is `patterns/go-config.md`'s `Secret`
  - [ ] Handed to a program the tool runs, it never travels on that program's command line
- [ ] A secret that holds a control character is refused where it is read (`patterns/go-cli.md` *Config precedence*)
- **If the tool reads no environment variable:**
  - [ ] `-h` names every input — it is the whole contract
- [ ] `.env` is gitignored, by the commit whose `Makefile` first loads it (`stack/makefile.md` rule 6) — tier 1
- **If the repo has a `.env`:**
  - [ ] No gate reads it — `check`, `ci`, `test`
  - [ ] Nothing a user installs reads it — tier 1

## Returning an error, or logging anything

`patterns/go-errors-logging.md` — wrapping, sentinels, and slog.

- [ ] Errors wrapped with `%w`
- [ ] Nothing *Never log* names reaches a log — tier 1

## Writing a comment, a README, a commit message, an error message, or a prompt

`STYLE.md` — point first, short sentences, plain words: the bar for everything a human
reads.

- [ ] Comments say *why*, not what
- [ ] The README leads with the point
- [ ] Commits are semantic (`type(scope): subject`)
- [ ] Any LLM prompts follow `patterns/llm-prompting.md`

## Writing a test

`patterns/go-testing.md` — what to test, and what never to fake.

- [ ] `go test -race -shuffle=on ./...` passes
- [ ] Core logic in `internal/` covered exhaustively (all rules/edge cases)
- [ ] No test sends a request off this machine — tier 1
- **`run()` is table-tested:**
  - [ ] Happy path per subcommand (or the single command)
  - [ ] Unknown command and top-level `-h` where dispatch exists
  - [ ] Bad flag, and a stray argument before a flag (→ `errUsage`)
  - [ ] `-json` output parses back line by line with `encoding/json/v2`, where the flag exists

## Depending on someone else's system

`patterns/go-ports-adapters.md` — the port and its fake: build and test the tool before
the API is integrated.

- [ ] The adapter sits in its own package
- [ ] It defines no port of its own
- [ ] It exposes domain methods instead of `*http.Response`
- [ ] It imports `internal/domain` and nothing else of yours — `go list -deps` proves it
- [ ] Every port has a hand-written fake, never a mock
- [ ] Tests assert the outcome, not call counts or call order

## Calling an external API over HTTP

`patterns/go-http-client.md` — timeouts, retries, body limits.

- [ ] Uses an injected client with a timeout, never `http.DefaultClient`
- [ ] Never sets `InsecureSkipVerify` — tier 1
- [ ] Checks `resp.StatusCode`
- [ ] Caps the body it reads

## Adding an AI capability — a model that answers, summarises, extracts, or classifies

`patterns/go-llm-adapter.md` — the port, the prompt in `domain`, refusals as sentinels. The
key: `patterns/go-config.md` §A CLI holds its secret differently.

- [ ] The `claude-api` skill was loaded before the request was written
- [ ] The prompt and conversation shape live in `domain`
- [ ] A refusal is a domain sentinel — read **before** the text, or watched beside it on a stream
- [ ] The request is pinned by an `httptest` test rather than the live API

## Writing or tuning a prompt, or reading what a model wrote back

`patterns/llm-prompting.md` — prompt-writing rules, the thinking and effort settings, and
the reasoning that leaks into the visible answer.

- [ ] The thinking/effort setting is explicit
- [ ] The token ceiling covers thinking plus answer
- [ ] The visible answer was read: no reasoning leaked into it

## Storing anything between runs

`patterns/go-sqlite.md` — pragmas, pools, migrations. Prefer staying stateless.

- [ ] Pragmas: WAL, `busy_timeout`, `synchronous(NORMAL)`, `foreign_keys(1)` — tier 1
- [ ] Path made a file name — tier 1
- [ ] `sqlite.StrictPragmas(true)`
- [ ] SQL only via parameterized queries — tier 1
- [ ] Writes on a single connection: `SetMaxOpenConns(1)` + `_txlock=immediate` — tier 1
- [ ] `newTestDB` fails a test that leaves a pool in use (rule 8) — tier 1
- [ ] Migrations embedded and forward-only
- [ ] No migration drops a table a foreign key names (`patterns/go-data-deletion.md` rule 6) — tier 1

## Setting up the repo's commands or CI

`stack/makefile.md`, then `operations/ci.md` — there is no CI server; the Makefile is the
gate.

- [ ] `Makefile` at the repo root is `stack/makefile.md`'s, differing only as its rules 1, 3 and 5 allow
- [ ] Targets alphabetical
- [ ] `check` named as `.DEFAULT_GOAL`
- [ ] `make check` is green
- [ ] `make ci` is green on the commit being pushed, its `go version` line at the pin or a later patch — tier 1 for a security pin
- [ ] Nothing under `.github/workflows/`
- [ ] No `.github/dependabot.yml`
- [ ] No `export-ignore` in `.gitattributes`
- **If the project has OS-specific files (`//go:build <os>`, or a `_<os>.go` file name):**
  - [ ] `GOOS=<os> go vet ./...` passed for each such OS before the push — for `//go:build unix`, each Unix the tool claims, Linux at least, each with a `GOARCH` (`operations/ci.md`) (for a WebAssembly client, js/wasm is not `./...`: `check`'s line over `patterns/wasm-client.md` rule 3's package list is this box)
- **If a file carries a custom build tag, not a GOOS/GOARCH (`//go:build <tag>`, but not `ignore` or `unix`):**
  - [ ] `check` has a `go vet -tags <tag> ./...` line for each tag set (TinyGo's: `$(WASM_TAGS)`, `stack/makefile.md` rule 1)
- **If a recipe runs a tool whose output is committed or flashed (generated code, a module) — not `go build`, not a formatter:**
  - [ ] It names an exact version, never `@latest`, and every recipe running it as an installed binary checks that version first; a `go run …@$(V)` line is its own check

## Tagging and publishing a release

`operations/cli-release.md` — the release is a tag, and `go install` is the channel. A
`cmd/<name>` that a `make` target runs with `go run`, in a module that ships something
else, is never released: this section does not fire for it, and the target is its
interface.

- [ ] `make ci` is green on the commit being tagged
- [ ] The tag's message is the release note (an annotated tag)
- [ ] `go install github.com/andygeiss/<tool>@<tag>` (`…/<tool>/vN@<tag>` past v1, `…/cmd/<name>@<tag>` in a multi-binary module) resolves with an empty `GOMODCACHE`
- [ ] `<tool> -version` (or `<tool> version`) prints the tag
- [ ] No release binaries — not until a user without a Go toolchain asks
- [ ] Semver honored: breaking changes to flags, exit codes, `-json` fields, or the meaning of stdout output only in a major release, or a minor while the module is v0
- [ ] Past v1 the module path carries `/vN`

## Fixing something measurably slow

`patterns/go-performance.md` — and not before. No box: the rule is *don't*.
