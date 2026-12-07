# Pattern: Go CLI

**Tier 2** (shape — waived only on the record) · Last verified: 2026-09-05

**One rule here is tier 1 and never waived:** a secret never arrives on a command line,
the tool's own or that of a program it runs, and one the tool hands to a program goes
only into `cmd.Env` or a file only the user can read (*Config precedence*). Whether the
tool grows a `-json` flag is tier 3, chosen per project.

The mechanics behind [project-types/cli-tool.md](../project-types/cli-tool.md):
process skeleton, flags, streams, exit codes, version reporting, testing.

## The `run()` skeleton

`main` is wiring only; everything testable lives in `run`:

```go
var errUsage = errors.New("usage error")

func main() {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()
	err := run(ctx, os.Args[1:], os.Stdout, os.Stderr)
	switch {
	case err == nil:
	case errors.Is(err, errUsage):
		os.Exit(2) // message already printed where the error was detected
	default:
		fmt.Fprintf(os.Stderr, "mytool: %v\n", err)
		os.Exit(1)
	}
}

func run(ctx context.Context, args []string, stdout, stderr io.Writer) error {
	// parse flags, dispatch, do the work — everything returns errors upward
}
```

- **`os.Exit` appears in `main` only.** Anywhere else it skips deferred cleanup and
  makes the code untestable. All other code returns errors.
- **A tool that reads stdin takes it as a parameter too:** `run(ctx, args, stdin,
  stdout, stderr)`. Reaching for `os.Stdin` inside `run` undoes what the skeleton is
  for — the test would need a process to feed it.
- **`signal.NotifyContext`** cancels `ctx` on the first Ctrl-C/SIGTERM so the
  current unit of work can finish or roll back. The registration stays active
  until `stop()` runs, so further Ctrl-Cs are swallowed. Two kinds of tool MUST
  restore the force-kill escape hatch: one that can block on a read no context
  reaches, stdin above all, and one whose shutdown can take more than a heartbeat.
  Add `go func() { <-ctx.Done(); stop() }()` right after creating the context.
  The first signal cancels a context the stdin read never sees; the second one
  ends the tool (unregistering returns the signal to what it was: terminate, unless the tool was
  started with it ignored).
- **`run` maps the parser's three outcomes itself** when it uses
  [go-config.md](go-config.md)'s `parseConfig`: `flag.ErrHelp` returns `nil`, a
  `FlagSet` error returns `errUsage`, and any other one is printed and returns
  `errUsage` too — or `-h` and a bad value both exit 1 through the `default` above.
- **Exit codes:** `0` success, `1` failure, `2` usage error (the `flag` package's
  own convention). Scripts branch on these; don't invent more without documenting
  them in `-h`.

## Flags and subcommands

Stdlib `flag` only — one `FlagSet` per subcommand, `ContinueOnError` so parse
failures return instead of exiting from library code:

```go
func runFetch(ctx context.Context, args []string, stdout, stderr io.Writer) error {
	fs := flag.NewFlagSet("fetch", flag.ContinueOnError)
	fs.SetOutput(stderr)
	limit := fs.Int("limit", 10, "maximum items to fetch")
	jsonOut := fs.Bool("json", false, "emit one JSON object per line")
	if err := fs.Parse(args); err != nil {
		if errors.Is(err, flag.ErrHelp) {
			return nil // -h: usage already printed, exit 0
		}
		return errUsage // bad flag: message already printed by fs, exit 2
	}
	if fs.NArg() != 0 { // flag stops at the first argument: every flag after it was ignored
		fmt.Fprintf(stderr, "fetch takes no arguments: %q\n", fs.Arg(0))
		return errUsage
	}
	// ...
}
```

Dispatch is a switch, not a framework:

```go
func run(ctx context.Context, args []string, stdout, stderr io.Writer) error {
	if len(args) == 0 {
		fmt.Fprint(stderr, usage)
		return errUsage
	}
	switch args[0] {
	case "fetch":
		return runFetch(ctx, args[1:], stdout, stderr)
	case "version":
		fmt.Fprintln(stdout, version())
		return nil
	case "-h", "-help", "--help", "help":
		fmt.Fprint(stderr, usage)
		return nil
	default:
		fmt.Fprintf(stderr, "unknown command %q\n%s", args[0], usage)
		return errUsage
	}
}
```

Single-purpose tools skip dispatch entirely and parse flags directly in `run`.

## Config precedence

Flags win over environment variables win over built-in defaults — expressed by
making the env var the flag's default:

```go
addr := fs.String("addr", cmp.Or(os.Getenv("MYTOOL_ADDR"), "localhost:8080"), "server address (env MYTOOL_ADDR)")
```

`cmp.Or` takes the first non-zero value, so the whole precedence rule is one
stdlib call — no helper needed.

A CLI namespaces its variables with the tool's name (`MYTOOL_*`) and names them
in the `-h` text, so `-h` is the whole contract. The `Config` struct,
validation, and the secrets rules live in [go-config.md](go-config.md) — a
single-purpose tool with two flags does not need the struct, but everything
else there applies from the first flag.

**A secret is the one setting that does not follow that rule.** An API token in
`$MYTOOL_TOKEN` is inherited by every process the tool starts and printed by
anything that dumps the environment. So the token comes from a file, and the
environment variable is the documented fallback — the seam is spelled out in
[go-config.md](go-config.md) *A CLI holds its secret differently*.

The flag names the file, never the secret — beside the other flags, in the
subcommand:

```go
tokenFile := fs.String("token-file", os.Getenv("MYTOOL_TOKEN_FILE"),
	"file holding the API token (env MYTOOL_TOKEN_FILE; MYTOOL_TOKEN works too, and every child process can read it)")
```

And reading it is its own function, so every subcommand gets the same
precedence. A bad token is a configuration error, so `token` prints one line and
returns `errUsage`: the tool exits 2, as [go-config.md](go-config.md) rule 1 asks.
The subcommand calls it right after parsing its flags, before any work starts:

```go
// token prefers the file, because $MYTOOL_TOKEN leaks into every child process.
// Secret is go-config.md's type: a -v line that prints the config prints REDACTED.
func token(path string, stderr io.Writer) (Secret, error) {
	s, from := os.Getenv("MYTOOL_TOKEN"), "MYTOOL_TOKEN"
	if path != "" {
		b, err := os.ReadFile(path)
		if err != nil {
			fmt.Fprintf(stderr, "mytool: %v — fix -token-file or MYTOOL_TOKEN_FILE\n", err)
			return "", errUsage
		}
		s, from = string(b), fmt.Sprintf("token file %q", path)
	}
	s = strings.TrimSpace(s) // a file usually ends in a newline
	switch {
	case s == "":
		fmt.Fprintf(stderr, "mytool: no token in %s — put it there, or name a file with -token-file or MYTOOL_TOKEN_FILE\n", from)
	case strings.ContainsFunc(s, unicode.IsControl):
		fmt.Fprintf(stderr, "mytool: the token in %s holds a control character — write only the token, on one line\n", from)
	default:
		return Secret(s), nil
	}
	return "", errUsage
}
```

MUST NOT take a secret on the command line, as a flag's value or as an argument: it
shows up in `ps` and in shell history. A missing token file or an empty token is an
error, never a silent fall-through to no token — that answers "not signed in" and sends
the reader looking in the wrong place. So is a secret that holds a control character: a second
line in the file would make `net/http` refuse the header on every request.

**The same holds for a program the tool runs:** a secret never travels on its command
line. It goes into that command's own environment — `cmd.Env`, never `os.Setenv`, which
every later child would inherit — or into a file only the user can read, where the
program can be told to read one.

## Streams

- **stdout is data.** Parseable, pipe-friendly, treated as an API — semver rules
  in [operations/cli-release.md](../operations/cli-release.md). Nothing else goes
  there — no banners, no progress, no log lines.
- **stderr is everything else:** diagnostics, progress, usage text, errors.
  `mytool | wc -l` and `mytool > out.txt` must never capture noise.
- **Machine consumers get `-json`:** `encoding/json/v2` ([stack/go.md](../stack/go.md)),
  one object per line (ND-JSON), field names stable. Human-readable *formatting*
  MAY change between releases; the *meaning* of stdout output and every `-json`
  field name are major-version contract
  ([operations/cli-release.md](../operations/cli-release.md)).
- **No colors, spinners, or ANSI control sequences.** Plain lines survive pipes,
  CI logs, and `2>err.txt`. Progress on long operations is a plain line to stderr.
- **No prompts.** Input comes from flags, args, env, or stdin. Destructive
  operations take an explicit `-force` flag instead of asking "are you sure?".
- Support `-` as a filename meaning stdin/stdout where the tool reads or writes
  files — it makes the tool composable for free.

## Logging

A short-lived tool doesn't log — it prints to stderr, gated by a `-v` flag for
diagnostic detail. Reach for `log/slog` (per
[go-errors-logging.md](go-errors-logging.md), writing to stderr) only when the
tool runs unattended — in cron, CI, or long batch jobs — where structured,
greppable output earns its noise.

## Version

No ldflags ceremony — the toolchain already stamps everything:

```go
func version() string {
	info, ok := debug.ReadBuildInfo()
	if !ok {
		return "unknown"
	}
	if v := info.Main.Version; v != "" && v != "(devel)" {
		return v // stamped by the toolchain: go install @version, or VCS-derived (Go 1.24+)
	}
	return "unknown" // "(devel)" means no VCS metadata — the vcs.* settings are absent too
}
```

`go install github.com/andygeiss/<tool>@v1.2.3` reports `v1.2.3`. Since Go 1.24
a build from a git checkout also reports a VCS-derived version — the tag when
HEAD sits exactly on one, `+dirty` when the tree has uncommitted changes or untracked
files git does not ignore, otherwise a pseudo-version —
so `unknown` only appears for builds without VCS metadata (`-buildvcs=false`,
source tarballs), which carry no `vcs.*` build settings to fall back on either.
Expose it as a `version` subcommand or
`-version` flag — one of the two, matching the tool's shape.

**This reader is for printing, not for naming files.** `unknown` and a repeated
`+dirty` are harmless in a `-version` line and destructive as a cache-buster on
`immutable` static assets.

One trap, silent in both directions: **a v2+ tag only stamps as itself when the
module path carries the matching major suffix** (`github.com/you/tool/v2`).
Without it Go rejects the tag for the main module and reports a pseudo-version
off the last v1 tag instead — and `go install …/tool@latest` keeps resolving to
that v1 line too, so users of a "v2" tool silently get v1. The rule and its cost
are in [operations/web-application.md](../operations/web-application.md)
*Version stamping*; the check is `go version -m` on a clean tagged build.

## Long-running work

- Pass `ctx` all the way down: every loop checks it between iterations, and every
  I/O call that takes a context gets this one. A read from stdin takes none, so the
  escape hatch above is the way out of it. `ctx.Err()` after the loop tells you
  whether you finished or were interrupted — an interrupted run SHOULD exit non-zero.
- Partial work must be safe: either each unit of work is atomic (SQLite
  transaction, or a temp file in the same directory written, `Sync`ed, closed and
  then renamed: without the `Sync` a crash can leave the new name on an empty
  file) or the tool is idempotent so rerunning repairs the interruption.

## Testing

`run` takes its streams and args, so tests need no process machinery. A test
never lets the developer's shell pick the server or the token: it clears every
`MYTOOL_*` variable, writes its own token file and points `-addr` at a server it starts
itself, so a configured shell cannot send its real token to the real API:

```go
func TestRun_Fetch(t *testing.T) {
	// No t.Parallel: t.Setenv forbids it, and restores each variable afterwards.
	for _, k := range []string{"MYTOOL_ADDR", "MYTOOL_TOKEN", "MYTOOL_TOKEN_FILE"} {
		t.Setenv(k, "")
	}
	tokenFile := filepath.Join(t.TempDir(), "token")
	if err := os.WriteFile(tokenFile, []byte("test-token\n"), 0o600); err != nil {
		t.Fatal(err)
	}
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// answer the way the real API does
	}))
	t.Cleanup(srv.Close)

	var stdout, stderr bytes.Buffer
	args := []string{"fetch", "-addr", srv.Listener.Addr().String(), "-token-file", tokenFile, "-limit", "2"}
	err := run(t.Context(), args, &stdout, &stderr)
	if err != nil {
		t.Fatalf("run: %v (stderr: %s)", err, stderr.String())
	}
	// assert on stdout.String()
}
```

Table-test the argument surface, each case with the same cleared variables and
fake server: happy path per subcommand (or the single
command), unknown command and top-level `-h` where dispatch exists, bad flag
and a stray argument before a flag (expect `errUsage`), and — where `-json` exists — that each line of the output
parses back with `encoding/json/v2`. Strategy and coverage bar per
[go-testing.md](go-testing.md).
