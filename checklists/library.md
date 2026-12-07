# Library — Triggers and Definition of Done

**Last verified: 2026-09-05**

One topic per section: **the moment it fires, the document that rules it, and what done
looks like.** Read a section before you write the thing it covers; walk its boxes before
you call the work complete. A section with no box is the honest answer where the document
rules something no milestone can verify. Paths are from the repository root.

Every unchecked box is either fixed or waived on the record — the waiver format lives in
`README.md` under *Which rules can be waived*. A tier-1 box says so itself, and has
no waiver; there is a fix. After v1.0.0 the compatibility boxes are a promise to every
consumer.

## Every library

No trigger: these fire for every library. Language conventions are ruled by `stack/go.md`;
layout, doc comments, and release mechanics by `patterns/go-library.md`; the port rules by
`patterns/go-ports-adapters.md`. All three are required reading. The API contract boxes
stand for `project-types/library.md` *API design rules*.

### Justification

- [ ] A second project actually imports (or is about to import) this — extracted, not invented
- [ ] `LICENSE` file present (public repo)

### Stack compliance

- [ ] `go.mod` says `go 1.27`, matching `VERSIONS.md`, and has no `toolchain` line
- [ ] Zero third-party dependencies, or each one waived
- [ ] No `main` package
- [ ] No embedded assets
- [ ] No logging — errors are returned, not printed
- [ ] Implementation detail is inaccessible to consumers: unexported in a single-package library, under `internal/` when multi-package
- [ ] The exported surface is the minimum needed

### API contract

- [ ] Accept interfaces, return structs
- [ ] `context.Context` is the first parameter on anything that does I/O or can block
- [ ] Zero values usable, or a single `New(...)` with a config struct
- [ ] No functional options except on an API with many independent optional knobs
- [ ] No panics across the API boundary except documented programmer error
- [ ] No `init()` side effects
- [ ] No package-level mutable state but its sentinel errors
- [ ] No unowned goroutines — lifecycles have `ctx` or `Close`

### Compatibility

- [ ] v0 until proven by ≥2 consumers
- [ ] No `replace` directives on main
- **Once v1.0.0 is tagged:**
  - [ ] It was tagged deliberately
  - [ ] No change since that `patterns/go-library.md` *Release mechanics* counts as major
  - [ ] The module path would be `/v2` for any post-v1 break — and that was fought hard

### Documentation

- [ ] Package doc comment shows the primary entry point; reads well on pkg.go.dev
- [ ] Every exported symbol documented
- [ ] Runnable `Example` functions for the main entry points (they compile under `make check`)
- **README:**
  - [ ] Install line
  - [ ] 30-second example
  - [ ] Link to this baseline, `https://github.com/andygeiss/baseline`
  - [ ] Any waived rule recorded in the format `README.md` *Which rules can be waived* defines
- [ ] `SPEC.md` at the repo root, shaped by `README.md` *The task brief*

### The brief

- [ ] Every *done means* line is true
- [ ] Nothing outside *guardrails* changed

## Returning an error across the API boundary

`patterns/go-errors-logging.md` — wrapping and sentinel errors. Libraries return and
consumers log, so *Never log* binds what an error holds.

- [ ] Branchable failures exported as sentinel errors
- [ ] No returned error holds what *Never log* names — tier 1

## Writing a comment, a doc comment, a README, a commit message, an error message, or a prompt

`STYLE.md` — point first, short sentences, plain words: the bar for everything a human
reads.

- [ ] Doc comments follow godoc
- [ ] Other comments say *why*, not what
- [ ] The README leads with the point
- [ ] Commits are semantic (`type(scope): subject`)
- [ ] Any LLM prompts follow `patterns/llm-prompting.md`

## Writing a test

`patterns/go-testing.md` — plus the external-test-package and fuzz rules in
`project-types/library.md`.

- [ ] `go test -race -shuffle=on ./...` passes
- [ ] Exported API tested from `package foo_test` (consumer's view)
- [ ] Edge cases and error paths covered exhaustively
- [ ] No test sends a request off this machine — tier 1
- [ ] Fuzz test + seed corpus for every parser and any function taking untrusted input

## Setting up the repo's commands or CI

`stack/makefile.md`, then `operations/ci.md` — there is no CI server; the Makefile is the
gate.

- [ ] `Makefile` at the repo root is `stack/makefile.md`'s, differing only as its rules 1, 3 and 5 allow — for a library, the cut: no `MAIN`, `run`, `build`, `clean`
- [ ] Targets alphabetical
- [ ] `check` named as `.DEFAULT_GOAL`
- [ ] `make check` is green
- [ ] `make ci` is green on the commit being pushed, its `go version` line at the pin or a later patch — tier 1 for a security pin
- [ ] Nothing under `.github/workflows/`
- [ ] No `.github/dependabot.yml`
- [ ] No `export-ignore` in `.gitattributes`
- **If the project has OS-specific files (`//go:build <os>`, or a `_<os>.go` file name):**
  - [ ] `GOOS=<os> go vet ./...` passed for each such OS before the push — for `//go:build unix`, each Unix the library claims, Linux at least, each with a `GOARCH` (`operations/ci.md`)
- **If a file carries a custom build tag, not a GOOS/GOARCH (`//go:build <tag>`, but not `ignore` or `unix`):**
  - [ ] `check` has a `go vet -tags <tag> ./...` line for each tag set (TinyGo's: `$(WASM_TAGS)`, `stack/makefile.md` rule 1)
- **If a recipe loads `.env` (`stack/makefile.md` rule 6):**
  - [ ] `.env` is gitignored, by the commit whose `Makefile` first loads it — tier 1
  - [ ] No gate reads it — `check`, `ci`, `test`
  - [ ] Production never uses it — tier 1
- **If a recipe runs a tool whose output is committed or flashed (generated code, a module) — not `go build`, not a formatter:**
  - [ ] It names an exact version, never `@latest`, and every recipe running it as an installed binary checks that version first; a `go run …@$(V)` line is its own check

## Tagging a release

`patterns/go-library.md` §Release mechanics — semver tags under
`operations/cli-release.md`'s tag discipline, with the library's contract in place of
the CLI's.

- [ ] `make ci` is green on the commit being tagged
- [ ] The tag's message is the release note (an annotated tag)

## Accepting an HTTP client from a consumer

`patterns/go-http-client.md` — what the consumer owns, and why the library never builds
one.

- [ ] If it speaks HTTP: the client is a parameter, not built inside — the consumer owns timeouts and retries

## Fixing something measurably slow

`patterns/go-performance.md` — and not before. No box: the rule is *don't*, so a finished
task has nothing to check.
