# Stack: Make

**Tier 2** (shape — waived only on the record) · Last verified: 2026-11-10

**Two of rule 6's four limits are tier 1 and never waived:** `.env` is gitignored by the
commit whose `Makefile` first loads it, and production never uses it. A committed `.env`
leaks a secret permanently.

Every project ships one `Makefile` at the repository root, and it is the only command
surface: `make` runs every gate, `make ci` runs them against the commit, `make test`
and `make run` serve the inner loop.
Make is boring and already installed on every machine. macOS's Command Line Tools
ship GNU Make **3.81**; that version is the compatibility floor.

Make here is a **command runner, not a build system**. The Go toolchain owns all
dependency tracking and caching; Make-level file dependencies would only redo that
work incorrectly. Every target is therefore `.PHONY` and always runs.

## The canonical Makefile (copy verbatim)

```make
# Copied from the baseline (stack/makefile.md). Adjust per its rules 1, 3 and
# 5; record any other deviation in the README.

# The main package: ./cmd/server for a web application, . for a single-binary
# CLI.
MAIN = ./cmd/server

# Targets are alphabetical, so the default is named rather than first.
.DEFAULT_GOAL = check
.PHONY: build check ci clean fmt run test

# Release-shaped local binary in bin/ (go build creates the directory).
build:
	CGO_ENABLED=0 go build -trimpath -o bin/ $(MAIN)

# Default. Every gate, in this order (operations/ci.md), against the working
# tree. Run before every commit.
check:
	test -z "$$(gofmt -l .)" || (gofmt -l . && exit 1)
	go vet ./...
	go fix -diff ./...
	go run honnef.co/go/tools/cmd/staticcheck@latest ./...
	go run golang.org/x/vuln/cmd/govulncheck@latest ./...
	go mod tidy -diff
	go test -race -shuffle=on ./...
	CGO_ENABLED=0 go build -trimpath ./...

# The same gates against the commit: a file never added, or a .env, cannot
# make it green. Run before every push. go version runs first, inside the
# copy, so the run records which toolchain ran. The archive goes through a
# file so git's exit status stops the run; one shell line so the trap cleans
# up when check ends, green or red.
ci:
	t=$$(mktemp); d=$$(mktemp -d); trap 'rm -rf "$$t" "$$d"' EXIT; git archive -o "$$t" HEAD && tar -xf "$$t" -C "$$d" && go -C "$$d" version && $(MAKE) -C "$$d" check

clean:
	rm -rf bin/

# goimports first: go fix type-checks, so a missing import would stop the
# recipe before goimports could add it. go fix applies each fixer once and one
# rewrite exposes the next, so it repeats until its own diff is empty — bounded,
# so a fixer that cannot converge fails the recipe instead of hanging it.
# goimports again last: the import go fix adds to a single-import file is a
# second declaration, which gofmt keeps and only goimports merges.
fmt:
	go run golang.org/x/tools/cmd/goimports@latest -w .
	n=3; until go fix -diff ./... > /dev/null 2>&1; do [ $$n -gt 0 ] || exit 1; go fix ./... || exit 1; n=$$((n - 1)); done
	go run golang.org/x/tools/cmd/goimports@latest -w .

# Loads .env when it is there, so a local start is one command. No gate may:
# check and test MUST NOT depend on a developer's machine (rule 6). One shell
# line, because each recipe line gets its own shell.
run:
	set -a; if [ -f .env ]; then . ./.env; fi; set +a; go run $(MAIN)

# The inner loop.
test:
	go test -race -shuffle=on ./...
```

## Rules

1. **`check` is the one list of gates, and `ci` runs that list against the
   commit.** `ci` MUST call `check` rather than list gates of its own: a gate
   added to `check` is in `ci` by construction. No `export-ignore` in
   `.gitattributes`: `git archive` honours it and the go command does not, so
   `make ci` would test a tree `go install` never builds.
   **A project MAY add a gate line to `check`, never take one away**, except a
   staticcheck line, as rule 5 allows. An added line checks what the
   canonical eight cannot see, and goes after them: a second target's vet
   (`GOOS=js GOARCH=wasm go vet …`), or a size limit on a committed artifact
   ([patterns/wasm-client.md](../patterns/wasm-client.md)). An added `go fix -diff`
   line joins `fmt`'s one bounded loop, which repeats every `go fix` until every
   `-diff` line is empty, its list computed once before the loop and failing closed
   (`l=$$(<list>) && test -n "$$l" && n=3 && until <canonical line> && <that line over
   $$l>; do …`), never a `;` after the list, which fails open: a rewrite in a package
   both builds compile can expose a fixer in the other.
   **A file behind a custom build tag (not a GOOS or GOARCH) MUST be vetted
   under that tag**, one `go vet -tags <tag> ./...` line per tag set (but not
   `ignore`, which marks generator scripts and fails `go vet -tags ignore ./...`, nor
   `unix`, which each OS's vet covers): the canonical lines read the default build, so
   a tagged file can stop compiling with every gate green. TinyGo's tags get an ordinary
   line, `go vet -tags $(WASM_TAGS) ./...`
   ([patterns/wasm-client.md](../patterns/wasm-client.md) rule 3 names the variable).
   It passes because every file in a package the host cannot build carries
   `js && wasm`: one that imports `syscall/js`, and every other file in its package
   (`tinygo && js && wasm` for a TinyGo-only one). A counterpart in a package both
   builds compile negates its file's constraint exactly: `!tinygo || !js || !wasm` for
   a `tinygo && js && wasm` file, `!tinygo` for a `tinygo` one. A `tinygo`-only file
   fails the line when it imports a package the host cannot build (`syscall/js`, or one
   made only of `js && wasm` files), uses a name only a file the host skips declares (by
   a `js`/`wasm` tag or a `_js`/`_wasm` file name), or meets a counterpart that does not
   negate it.
2. **Portable subset only.** The file MUST run under GNU Make 3.81: `=`
   assignment, `.PHONY`, `.DEFAULT_GOAL` (new in 3.81, so exactly at the floor),
   plain tab-indented recipes. MUST NOT use post-3.81 features (`.ONESHELL` —
   3.82; `::=` and `$(file …)` — 4.0), BSD-make extensions, or pattern-rule
   metaprogramming. Comments never share a line with a variable assignment —
   Make keeps the whitespace before `#` as part of the value.
3. **Target names are the interface, and they are alphabetical.** `build`,
   `check`, `ci`, `clean`, `fmt`, `run`, `test` mean the same thing in every
   repository. You find a target by its name, not its place, which is why
   `.DEFAULT_GOAL` names the default instead of the first line being it.
   A project MAY add a target for a real recurring command (`db-reset`, …), in
   its alphabetical place, never speculatively; a Makefile growing past one
   screen beyond what its patterns require is over-engineering.
4. **No tool bootstrapping, no ldflags, no release logic, no deployment.** Dev
   tools run via `go run …@latest` — the dev-tool exception in
   [stack/go.md](go.md)'s approved list, with the rationale in
   [operations/ci.md](../operations/ci.md). Go caches the downloads, but the
   `@latest` lookup asks the proxy on every run, so `check` and `fmt` need the
   network. Versions come from `debug.ReadBuildInfo`, never `-ldflags`
   ([patterns/go-cli.md](../patterns/go-cli.md)). A CLI's release is a tag
   ([operations/cli-release.md](../operations/cli-release.md)). **A web
   application's deployment belongs to the operations repository**, which knows
   the server.
   **A tool whose output ships is pinned to an exact version.** `@latest` is for
   a tool that passes or fails, which can redden a run but never change the
   binary ([operations/ci.md](../operations/ci.md)). A generator, compiler, or
   transpiler whose output is committed or flashed MUST name its version, in a
   variable (rule 5), so a new release cannot change the artifact without a
   commit. A tool with a [VERSIONS.md](../VERSIONS.md) row, like TinyGo, takes
   that row's version; the variable only makes it checkable. Every recipe running
   an installed binary (`tinygo`, `wasm-opt`) checks that version first, a
   `tinygo test` line in `check` too; a `go run …@$(V)` line is its own check. A
   compiler running tests is not the pass-or-fail tool `@latest` is for: one commit
   passes under TinyGo 0.42, whose `testing.AllocsPerRun` always returns 0, and fails under
   0.44, which counts. A formatter (`goimports`, `go fix`) is outside this rule: its
   output is source, reviewed in the diff. So is `go build`: the Go row pins the
   toolchain.
5. **Adjustments** — exactly these, nothing else:
   - *Single-binary CLI* (`MAIN = .`): a build of `.` drops `./<tool>` into the
     repository root — the checklist's `go build .`, and `check`'s
     `go build ./...` too when it matches only the main package, since one main
     package is not "multiple packages". Extend `clean` to `rm -rf bin/ <tool>`
     and add `/<tool>` to `.gitignore`; the leading slash keeps an
     `internal/<tool>/` package tracked. A tool that does nothing without
     arguments deletes `run`, which could only print its usage and fail.
   - *Multi-binary module* (the sanctioned `cmd/<name>/` layout): set
     `MAIN = ./cmd/<name>` for the binary `run` serves, and in `build` replace
     `$(MAIN)` with `./cmd/...` so every binary lands in `bin/`; reword the
     comments above those two lines to match.
   - *Library:* delete `MAIN`, `run`, `build`, and `clean` (nothing creates
     `bin/`) and trim `.PHONY` to `check ci fmt test` — `check`'s
     `go build ./...` already proves everything compiles.
   - *The staticcheck lines, held back as
     [operations/ci.md](../operations/ci.md) says:* pinned to the previous
     staticcheck version while a release of it breaks the gate, or taken out
     under a dated README waiver while no staticcheck release reads the pinned
     Go's export data — and restored once the cause clears.
   - *A `go fix` fixer judged wrong:* switched off by name, `-<fixer>=false`, on
     every `go fix` command in `check` and `fmt` until the code no longer trips it
     ([operations/ci.md](../operations/ci.md)).
   - *A variable beside `MAIN`:* for a value two places must agree on — recipes,
     lines of one recipe, or a recipe and a test (a size limit `check` and a build
     target both test) — a pinned tool version (rule 4), or a value a person
     overrides for one run (`make bench HOST=…`). One plain `=` assignment each,
     with its comment on the line above. No recipe branches on one — conditionals
     stay banned; a line that fails on one (`test "$$v" = … || exit 1`) is a gate,
     not a branch.
6. **`run` loads `.env` when it is there. No gate does.** A binary that
   needs a token or a database URL otherwise needs two commands to start, and
   the second one is the one people forget. The recipe above is the whole
   mechanism — `set -a` exports what the file sets, `if [ -f .env ]` makes the
   file optional. Four limits keep it honest, and all four are MUST:
   - **No gate reads it.** A `check` or `test` that read `.env` would pass on
     the developer's machine and fail in `make ci`. `ci` runs the gates against
     the committed repository and nothing else, and `.env` is not committed.
     `build`, `clean`, and `fmt` read nothing either. A rule-3 target a person
     runs by hand to start or measure the program — a second local server, a
     benchmark against the models `.env` names — MAY load it with `run`'s line.
   - **The file is optional.** A fresh clone must still start, and fail on the
     binary's own missing-configuration message
     ([patterns/go-config.md](../patterns/go-config.md) rule 1) rather than on
     a shell error about a missing file.
   - **`.env` is in `.gitignore`, by the commit whose `Makefile` first loads it** —
     with `run`'s recipe or another target's, so a library without `run` is bound too.
     A committed `.env` holding a secret is the anti-pattern go-config.md bans;
     being uncommitted is exactly what makes the file allowed to hold one.
   - **Production never uses it.** Deployments pass secrets as files
     (go-config.md, *Secrets*). `.env` is a convenience for a developer's own
     machine and MUST NOT be part of how anything deploys.

## Why each target

- **`build`** — release-shaped (`CGO_ENABLED=0`, `-trimpath`), so "works
  locally" describes the artifact that ships, not a CGO-tainted cousin.
  `bin/` belongs in `.gitignore`.
- **`check` as the default** — typing `make` answers the only question that
  matters before a commit: are the gates green? It duplicates the `test` line
  instead of depending on the target so the gates run in one fixed order; two
  identical lines beat a clever prerequisite graph.
- **`ci`** — the question before a push: are they green *on the commit*? Read
  the `go version` line.
- **`clean`** — removes local build outputs only (`bin/`, plus the root binary
  in a `MAIN = .` layout, rule 5). MUST NOT touch Go's build or module caches;
  they are correct and shared.
- **`fmt`** — the two mutating fixers: `goimports` (gofmt + import management,
  per [stack/go.md](go.md)) settles the imports so `go fix`, which type-checks,
  can rewrite to current idiom; on code that does not type-check, `fmt` fails.
  `go fix` applies each fixer once, so it repeats until its own `-diff` is
  empty, and fails after three passes that leave one. `goimports` runs again
  after it, because the import `go fix` adds to a single-import file is a second
  declaration. Their read-only twins in `check`, `gofmt -l` and `go fix -diff`,
  stay the authority on "is it done".
- **`run`** — `go run`, not build-then-execute; the build cache makes it fast
  and there is no stale binary to accidentally re-run.
- **`test`** — always `-race -shuffle=on`, exactly as `check` runs it. `-shuffle`
  is not a cacheable flag, so every run re-executes every package: the cost is the
  module, not the diff, and no change to the suite buys a cache hit. If that is too
  slow, the flag is the decision, not the suite.

## What NOT to add

The classic Makefile over-engineering, all banned: self-documenting `help`
targets (awk over `##` comments), colored output, `install` and `deploy`
targets, Docker targets, GOOS/GOARCH matrix loops (the rare by-hand
cross-compile is one shell line in
[operations/cli-release.md](../operations/cli-release.md), never a target),
includes, and conditionals on the host OS.
