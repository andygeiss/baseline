# Engineering Baseline

**Single source of truth for how I build software.** This repository closes the gap
between an LLM's training data and the current state of the art. AI agents working on
any of my projects MUST consult this baseline before making stack, version, or pattern
decisions — do not rely on training data for anything covered here.

**Scope: how software is built here, not how a server is run.** Deployment,
servers, containers, and their versions live in the operations repository
(`baseline-ops`). The seam is one question — *does this fact change the code, or
only the server?* — and this repository owns the first answer. What it publishes
to the second is one document: the deployment contract in
[`operations/web-application.md`](operations/web-application.md).

**The bar: production grade, simplicity first, performant and secure out of the box.**
Boring technology, one static Go binary, hypermedia over JavaScript, security as
layered defaults rather than a checklist. Every rule exists to make the *default*
path the correct one — an agent that follows the documents verbatim ships a correct,
hardened application without inventing anything.

- **Last verified:** 2026-09-08
- **Format:** Markdown only, plus the MIT `LICENSE`. No code, no CI, no build
  steps. Documents are the product.
  The one piece of tooling is the root `Makefile`: it installs the baseline into
  Claude Code, measures its read paths against the budgets below (`make tokens`),
  and checks its own shape (`make structure`) — it builds nothing.

## How to use this repository

**AI agents: read [SKILL.md](SKILL.md), not this file.** It carries the whole protocol —
the core values, the task brief, the reading order, the date check, the tier summary, and
how work is handed back — in a fifth of the tokens, because everything below is written
for whoever maintains the corpus rather than whoever is building with it. The two sections
here an agent ever needs are [The task brief](#the-task-brief) and
[Which rules can be waived](#which-rules-can-be-waived), and SKILL.md links straight to
each at the moment it applies — a missing `SPEC.md`, a rule about to be skipped. The
project-type tables link the first as well.

Keeping the protocol in one file and not two is deliberate. It used to live in both, and
a protocol stated twice is a protocol that drifts in one of the copies — the same reason
[`patterns/security-headers.md`](patterns/security-headers.md) refuses to let any other
document restate the CSP.

For a human reading along: the corpus is a tree. [`project-types/`](project-types/) is
the entry point per kind of project (the brief's Job decides which) — a short *Required
reading* list and the decisions made before the first line of code.
[`checklists/`](checklists/) is everything after that, one section per topic: **the
moment it fires, the [`stack/`](stack/) or [`patterns/`](patterns/) document that rules
it, and the boxes it will be checked against.** Routing and the definition of done are
one file because a change to an existing project reads the sections it fires and nothing
else — the most common thing anyone does here — and because a trigger pointing at a
document no box ever checks is how a rule goes missing. It still stands on its own.

**Check the dates before you trust any of it.** Every document carries a
`Last verified:` date. If today is more than **90 days** after that date, say so to the
user before following the document, and name what you think has moved (a Go release, an
htmx release, an scs release). A stale baseline still beats a guess — it does not beat
asking. This is the one place where "the baseline wins over training data" softens: past
90 days, put both numbers in front of the user instead of silently picking one.

## Install into Claude Code

`make install` symlinks this repo to `~/.claude/skills/engineering-baseline`;
`make uninstall` removes the symlink.

```sh
make install
```

Claude Code then loads the baseline as a skill ([SKILL.md](SKILL.md)) whenever a
stack, version, or pattern decision comes up. The symlink keeps the repository
the single copy — `git pull` is the update mechanism. This Makefile is repo
tooling, not the project Makefile that [stack/makefile.md](stack/makefile.md)
prescribes. That document's rules (including the `install`-target ban) govern
projects built *from* the baseline, not the baseline itself.

## Repository structure

```
baseline/
├── checklists/                     ← triggers + definition of done per project type
│   ├── cli-tool.md
│   ├── library.md
│   └── web-application.md
├── LICENSE                         ← MIT
├── Makefile                        ← make install / make uninstall (Claude Code)
├── operations/                     ← the gates, releases, and the deployment contract
│   ├── ci.md
│   ├── cli-release.md
│   └── web-application.md
├── patterns/                       ← concrete, copyable implementation patterns
│   ├── css-icons.md
│   ├── css-layout.md
│   ├── css-motion.md
│   ├── css-surfaces.md
│   ├── css-tokens.md
│   ├── css-typography.md
│   ├── design-system.md
│   ├── glossary.md
│   ├── go-auth-sessions.md
│   ├── go-authorization.md
│   ├── go-background-work.md
│   ├── go-cli.md
│   ├── go-config.md
│   ├── go-data-deletion.md
│   ├── go-email.md
│   ├── go-errors-logging.md
│   ├── go-file-uploads.md
│   ├── go-forms-validation.md
│   ├── go-http-client.md
│   ├── go-http-server.md
│   ├── go-library.md
│   ├── go-llm-adapter.md
│   ├── go-performance.md
│   ├── go-ports-adapters.md
│   ├── go-project-layout.md
│   ├── go-sqlite.md
│   ├── go-testing.md
│   ├── htmx-lists.md
│   ├── htmx-live-updates.md
│   ├── htmx-server-rendering.md
│   ├── llm-prompting.md
│   ├── local-https.md
│   ├── pwa.md
│   ├── security-headers.md
│   ├── time-and-dates.md
│   └── wasm-client.md
├── project-types/                  ← entry point per kind of project
│   ├── cli-tool.md
│   ├── library.md
│   └── web-application.md
├── README.md                       ← you are here: the maintainer's file
├── SKILL.md                        ← makes the repo a Claude Code skill
├── stack/                          ← per-technology conventions
│   ├── css.md
│   ├── go.md
│   ├── html.md
│   ├── htmx.md
│   └── makefile.md
├── STYLE.md                        ← how everything for humans is written
├── VERIFICATION.md                 ← the tag gate, and the standing arguments
└── VERSIONS.md                     ← pinned versions, dated, with sources
```

## Core engineering values

The six that apply to every project regardless of type — boring technology, no
JavaScript, server as the source of truth, simplicity over cleverness, current rather
than bleeding edge, and writing for humans — are stated in full in
[SKILL.md](SKILL.md) *Core values*, so that an agent gets them without reading this
file. They are not repeated here for the same reason the protocol is not.

## Which rules can be waived

Almost every rule here is a MUST, so a MUST alone does not tell you what is
load-bearing. These three tiers do. They are the reading order when two rules collide
and the answer to "can we skip this one?".

**Every document in [`patterns/`](patterns/) and [`stack/`](stack/) stamps its tier on
the line under its title** — `**Tier 2** (shape — waived only on the record) · Last
verified: 2026-08-17` — and names any rule inside it that sits in a
different tier. That stamp is the local
answer for an agent that opened one document mid-task; this section is the definition
behind it. When the two disagree, this section wins and the document is the defect.

**Tier 1 — Safety. Never waived.** A project that cannot meet one of these does not ship.
**The test is what the rule protects, not where it is written down: a rule is tier 1 when
dropping it loses data, leaks it, or hands over an account.** Apply the test; the list
below is what it currently catches, not the definition.

**A tier-1 rule is stated once, in the document that owns it.** That document's header,
the list below, and a checklist box each name the rule in a few words and point at it.
None of them repeats its conditions: a
condition copied to four places drifts in three of them. A condition found only in a
header, in this list, or in a box is a defect — move it into the rule, and only then
trim the copy. The 2026-11-10 run brought the documents it read to this form; what it
left is in [VERIFICATION.md](VERIFICATION.md) *Owed*.

- The request surface: the cross-origin check and no mutation on a GET, the request
  body cap, and the ops listener never proxied
  ([patterns/go-http-server.md](patterns/go-http-server.md)); the security-header policy
  ([patterns/security-headers.md](patterns/security-headers.md)); escaping, and no boost
  on a link or form whose answer is not a page ([stack/htmx.md](stack/htmx.md) rule 8).
- A WebSocket: the `Origin` check at its handshake, what the socket may never make or
  change, the credential it acts under, its message and control-frame size caps, and
  its handler's return ([patterns/wasm-client.md](patterns/wasm-client.md) rules 5 and
  6, and the parts rules 7 and 8 mark).
- Who is signed in: the session cookie and what its store must do, renewal and logout,
  what a password change asks for, ends and writes, no enumeration, password
  hashing, the rate limits, the reset token, every machine-token rule, and re-resolving
  a long-lived connection ([patterns/go-auth-sessions.md](patterns/go-auth-sessions.md)).
- Parameterized SQL, the SQLite pragmas and the guard on the DSN that carries them
  (rule 10), the single-writer pool, and closing what that pool hands out (rule 8)
  ([patterns/go-sqlite.md](patterns/go-sqlite.md)).
- Whether the signed-in actor may touch the row it asked for: the actor in the store
  signature, the predicate in the SQL (a membership held only in memory: its rule 6), the
  two answers being indistinguishable, and a route's protection not being optional where
  it is registered ([patterns/go-authorization.md](patterns/go-authorization.md)).
- A file a user handed you: the generated stored name, the type decided by sniffing the
  bytes, the download served by a handler rather than a file server, the attachment
  default, no boost on a link to it, and the janitor's two limits
  ([patterns/go-file-uploads.md](patterns/go-file-uploads.md)).
- What a delete reaches, and what still authenticates once it has: an `ON DELETE` action
  on every table with a column naming the person, their queued mail and their bytes going with
  them, a credential resolving to a row rather than to an id, a user id never handed out
  twice, and no migration dropping a table a foreign key names
  ([patterns/go-data-deletion.md](patterns/go-data-deletion.md)).
- A link in an outgoing email built from `Config` and never from the request, a
  header value refused when it holds CR or LF, the log transport refused in production,
  and an answer that never changes with the send's outcome
  ([patterns/go-email.md](patterns/go-email.md)) — the first two resting on the boot
  checks of [patterns/go-config.md](patterns/go-config.md) rules 8 and 9.
- What never reaches a log ([patterns/go-errors-logging.md](patterns/go-errors-logging.md)
  *Never log*).
- A test never sending a request off this machine
  ([patterns/go-testing.md](patterns/go-testing.md) *Idioms*).
- A deployment setting `ENV=prod` and `BASE_URL`, which turn on the `Secure` cookie and
  refuse the log mail transport ([operations/web-application.md](operations/web-application.md)
  *Environment contract*).
- The Go pin, when its note names a security fix
  ([operations/ci.md](operations/ci.md) *The Go version*).
- Every rule about how a secret is handled: a service's secret arrives as a file and its
  own type keeps it out of the logs ([patterns/go-config.md](patterns/go-config.md)
  *Secrets*), a CLI's never arrives on a command line, its own or
  that of a program it runs ([patterns/go-cli.md](patterns/go-cli.md)), and `.env` is
  gitignored and never used in production ([stack/makefile.md](stack/makefile.md) rule 6).

**The checklists mark this, they do not imply it.** A trigger section that is
tier 1 says so in its heading, and a box in it that is not says tier 2; anywhere else
the box, or the lead line of its section or group, says so. Nothing is
tier 1 because of the section it landed in —
that positional definition died when routing and the definition of done became one file
and the security boxes scattered across the topics that fire them.

There is no waiver form for a tier-1 rule; there is a fix. **A rule that meets the test
but is not listed here is still tier 1** — say so, and fix this section.

**Tier 2 — Shape. Waived only on the record.** The mandated stack and the structural
patterns: no framework, no hand-written JavaScript, the project layout, config
precedence, the error and logging conventions, the gates, the testing strategy. These
are what make every project here interchangeable — an agent that knows one knows all of
them. Waiving one is a real decision with a real cost, so it gets written down in the
format below.

**Tier 3 — Taste. Chosen per project.** The rules the documents already frame as a
choice: which surface style ([patterns/css-surfaces.md](patterns/css-surfaces.md)),
whether the app is installable ([patterns/pwa.md](patterns/pwa.md)), whether a developer
can reach it from a phone over HTTPS ([patterns/local-https.md](patterns/local-https.md)),
whether the project
keeps a `GLOSSARY.md` ([patterns/glossary.md](patterns/glossary.md)), whether a CLI grows
a `-json` flag, whether there is a brand web font. Pick one, name it in `DESIGN.md` or
the README, and stay consistent. No waiver needed — choosing is the rule.

**When two rules collide,** tier 1 beats tier 2, and tier 2 beats tier 3. Inside one tier, the more specific
document wins: a `patterns/` rule beats a `stack/` rule, which beats a `project-types/`
table row. **A collision you cannot resolve that way is a defect in this repository,
not a judgement call** — tell the user, pick the safer reading to keep moving, and fix
the corpus so the next reader never meets it.

**Recording a waiver.** A tier-2 waiver lives in the project's own README, in a section
a reader can find (`## Waived baseline rules` when the list is only waivers,
`## Baseline deviations` when conformance notes sit beside them). **The six fields are
the rule, not the heading:**

```markdown
- **No hand-written JavaScript** ([stack/html.md](...)) — waived 2026-08-15 by Andy.
  The barcode scanner needs `getUserMedia`, which has no hypermedia equivalent.
  Scoped to `web/static/js/scan.js`, 40 lines, no build step, CSP updated to match.
```

Every entry states the rule, the document, the date, who decided, why in one sentence,
and what contains the damage. The date and the decider are what a waiver is usually
missing: without them nobody can tell a considered exception from a two-year-old
shortcut nobody owns. **Do not label a waiver anything else.** A rule the project meets
by a different route is conformance, and a pattern the project never reaches is
unexercised — say which, because a reader hunting for gaps counts every bullet in that
section as one. "We didn't get to it" is not a waiver either; that is an open task, and
it belongs in the tracker.

## The task brief

**No code before the user has seen four fields.** The checklists guard the end of a task;
the brief guards the start. A task that arrives as one sentence gets finished by guessing.

Every task MUST carry:

- **Job** — what someone can do afterwards, in one sentence. Not the steps, not the files.
- **Why** — the pain removed, and for whom. Concrete: it breaks, it is slow, it costs an
  hour a week. No nameable pain, no task.
- **Guardrails** — only what the baseline does not already forbid: files not to touch,
  dependencies not to add, decisions to ask about first. The baseline is the standing
  guardrail; do not restate it. Anything noticed out of scope goes to the parking lot,
  not the diff.
- **Done means** — the end state you can check: what exists, what no longer exists,
  which gates are green, which checklist was walked. Deletion counts.

**The agent drafts; the user confirms, or lets the draft stand.** Fill missing fields from
the request, the repository, its `SPEC.md`, and this baseline. State the four, then ask
only what you cannot infer: one question at a time, each with a recommended answer — *why*
first because it reshapes the rest, then *done means*, then *guardrails*; the *job* is
usually the request itself. A declined question leaves the draft as the brief.

**Grill deeper only when the task changes the project's shape, outgrows the job in
`SPEC.md`, waives a tier-2 rule, or adds a dependency.** Shape is what
[SKILL.md](SKILL.md) sends to the full protocol: a second binary, a new external system,
the first database. Such a task gets the full interview: settle every decision the fired
checklist sections leave to the project, one at a time, until none is left open.
Everything else gets the four fields and nothing more. Asking does not answer a question
that needs something to look at — a layout, how an interaction feels. A throwaway is not
the code: build it, look, answer in one line, then settle the field.

**The brief is also the acceptance test.** Before declaring done, re-read it: every line
of *done means* is true, and nothing outside *guardrails* changed. Then walk the
checklist — its *Every …* section carries both as boxes.

### Where the answers live

The brief lives with the task — an issue, a PR description, or the first message of a
session — and expires when the task ships. A task brief is never a file; the one brief
that is a file is the project's, below. What outlives a task has a home:

| Field | Survives as |
|---|---|
| Job | The commit subject, rewritten to [STYLE.md](STYLE.md)'s `type(scope): subject` rule: `refactor(httpclient): remove the unused retry option`. `SPEC.md` too, if what the product does changed. |
| Why | The commit body. For a waived rule, the waiver entry's *why* field. |
| Guardrails | Nothing, by default. One that proves permanent moves to the project README or, through the next-steps list, to this baseline. A parking-lot item goes on the next-steps list, and into the tracker if the project keeps one; a baseline gap is the last bullet of [SKILL.md](SKILL.md) *Handing the work back*. |
| Done means | A test that fails when the end state stops holding. A deletion leaves nothing behind, on purpose. |

### SPEC.md

`SPEC.md` at the repo root is the project-level brief, and every project type requires
it. *Job* and *Why* say what the README's first two sentences say, one line each; when
they drift, `SPEC.md` wins. *Guardrails* are the constraints the baseline does not
already impose — the field points at the README's waiver section and the project's named
decisions, in the README or `DESIGN.md`, and never restates them. *Done means* is the
project's checklist plus `make ci`. A task brief is a delta against it. A project that
predates this rule writes `SPEC.md` from its README and the task at hand on its next
change — a fix, not a restart of the full protocol.

### Example

```
Job:        Readers of internal/httpclient see only options that are actually used.
Why:        Every reader stops at the retry option to work out whether retries
            happen. They never do — nothing sets it.
Guardrails: Nothing outside internal/httpclient changes. No new dependency.
            Parking lot: the default timeout looks wrong too — next steps, not
            this diff.
Done means: The option, its tests and its doc comment are gone; make ci green;
            web checklist walked; SPEC.md untouched — users see no change.
```

**The four fields are the rule, not the format.** One line each is enough for a small
task.

## Quality bar & verification

Two mechanisms, and a release needs both.

- **Adversarial review** hunts cross-document contradictions, traces every canonical
  snippet's mechanics, checks facts against upstream sources, and builds from the
  documents alone. It works one document at a time: a whole read that finds nothing
  high or medium moves that document's date, and a tag needs no known high and every
  known medium listed.
- **The reference implementation is the executable check.**
  [baseline-reference](https://github.com/andygeiss/baseline-reference) implements
  these rules end to end. It MUST be synced to every tagged release, and its
  `./verify.sh` MUST pass against the rules that release tags — the gate in
  [VERIFICATION.md](VERIFICATION.md) is the exact condition, and it is one
  `git diff` away from being checked rather than assumed.

The standard and the tag gate live in [VERIFICATION.md](VERIFICATION.md); what every
run found is on its tag's
[release page](https://github.com/andygeiss/baseline/releases). **Read its *Owed*
section before tagging:** it lists what the next run must read, and what is known and
not fixed. Keeping the current state there and not here is deliberate — a status
paragraph in two files is a status paragraph that goes stale in one of them.

## Maintenance protocol (humans)

- Every document carries a `Last verified:` date. Re-verify at least **every 3 months**,
  and always after a major release of Go (Feb/Aug) or htmx. Past 90 days an agent says
  so before it follows the document ([SKILL.md](SKILL.md) *First, check the date*) —
  that warning is the reminder. **A date moves when an independent reviewer has read the
  whole document as it stands and found nothing high or medium**
  ([VERIFICATION.md](VERIFICATION.md) *Grading a finding*). Nothing else moves it: not an
  edit, not a version update, not a read of a diff.
- **Run `make structure` and `make tokens` on any change to the corpus.** The first
  checks the two claims this repository makes about its own shape — the tree above
  against the real directory, and the tier stamp on every [`patterns/`](patterns/) and
  [`stack/`](stack/) document against the one format *Which rules can be waived* prints.
  Both exit non-zero, so a review pass gates on them instead of proofreading them. A
  claim of mechanical checkability that nothing checks is how a tree entry sits one line
  out of place through ten readings.
- **On every re-verification, update and re-scan every repository that is live:**
  the update line of [operations/ci.md](operations/ci.md) *Dependency updates* under
  the pin, the `go` line read and put back if it rose, one `chore(deps)` commit, then
  `make ci`.
  When the Go pin moved a major, `make fmt` under the new pin comes first, its rewrite
  as its own commit. No bot updates dependencies and no server scans untouched code
  ([operations/ci.md](operations/ci.md)). This cycle does both jobs.
- **Before tagging, walk the gate in [VERIFICATION.md](VERIFICATION.md),** all five
  conditions, as written there. Only the owner can ship a tag with the gate not met,
  and [VERIFICATION.md](VERIFICATION.md) *The tag gate* records that decision and what
  was not met. A release that skips the reference is not a release.
- When updating a version: update `VERSIONS.md` first, then any stack document that
  references behavior of that version. The Go
  pin also sits on [stack/go.md](stack/go.md)'s stamp line and in the
  `GOTOOLCHAIN=go<pin>` commands in [operations/ci.md](operations/ci.md);
  `git grep -n '1\.27'` lists every place the major sits. No date moves with a pin.
- **Ask what the release absorbed.** Every Go major (Feb/Aug) can take a rule's job into
  the standard library. Read the release notes with that question too, not only for
  behavior changes: a capability that lands in stdlib usually means a row leaves
  *Approved third-party dependencies* in [stack/go.md](stack/go.md) and arrives in
  *Modern stdlib choices*, and any pattern that prescribed the dependency is rewritten in
  the same commit. A dependency whose justification has expired is a live defect against
  core value 1, *Boring technology* — and the only two things that go looking for one
  are this bullet and the gap rule in [SKILL.md](SKILL.md) *Handing the work back*.
- **After moving anything out of this repository, sweep every consumer.** The
  operations split dropped facts its readers still needed. An extraction is not done
  when the file moves; it is done when nothing left behind still depends on it —
  the same sweep *Retiring a pattern* spells out below.
- New recurring decision in a project? Extract it into a pattern document here —
  the whole point is to never solve the same problem twice. Candidates arrive on the
  next-steps list of the work that found them ([SKILL.md](SKILL.md) *Handing the work
  back*). One project inventing something is not yet a pattern — a second project
  solving it the same way is the signal, and deciding is yours. **No new pattern lands
  while [VERIFICATION.md](VERIFICATION.md) *Owed* lists anything under *Unread, or read
  and never passed*,** apart from a wording fix listed there. A run clears that list
  first. Four sets of unread fixes piled up between v4.8.1 and v5.2.0 because
  each later run read only its own diff, and v5.1.0 and v5.2.0 each put a new pattern on
  top of them.
  What *Owed* lists as known and not fixed does not block one: a medium or a low may sit
  there, and so may what only upstream can fix.
- **A run's narrative goes on its tag's release page, never into a file.** A run log in
  the repository grows by construction — one narrative per release, forever — and costs
  every maintainer the re-reading. The release page is dated, linked to the tag, and
  findable; git history keeps the log that lived in VERIFICATION.md until v4.6.0, and
  the one that grew back under *Owed* until v5.2.0. *Owed* takes a line or two per
  debt, never the story.

### Size budgets

**Budget the read path, never the repository.** The repository total is vanity: this file
and [VERIFICATION.md](VERIFICATION.md) are a tenth of it and sit on no read path at
all, while the floor every web application pays before its first line of code is the
number that actually hurts. `make tokens` prints every budget below, plus the repository
total as a report it never gates on.

Two budgets cap a single document:

- **A [`patterns/`](patterns/) or [`stack/`](stack/) document stays within 3,800 tokens,
  prose and fenced code together.** One number, because a reader pays for both and a
  split budget only measures which side of the fence the author put the answer on — the
  first sweep to move code into prose passed a code cap and blew a prose cap without
  changing what anyone reads. `make tokens` still prints the split, as a diagnosis: past
  budget on prose usually means a document that owns two subjects, or prose that is
  arguing when it should be ruling; past budget on code means *Write to the reader's
  competence* below. **Aim at 1,800 for a new document;** 3,800 is the ceiling, not the
  target.
- **A checklist trigger section stays within 600 tokens.** A change needs only the
  sections it fires, so a section is the unit capped; past 600 it usually owns two
  subjects. A checklist's total is reported, not capped: an agent that reads the whole
  file pays it, it grows by one section per pattern, which is the corpus doing its job,
  and the floor below still bounds it.

Three budgets cap a path somebody walks:

- **The floor stays within 25,000 tokens** — `SKILL.md`, `VERSIONS.md`, the project-type
  document, its checklist, and every *Required reading* entry. That is what an agent pays
  before writing a line, and the headroom is not an invitation. A document belongs on that
  list only if it changes a decision made *before* the first line of code; everything you
  can read at the moment you write the thing is a trigger section in the checklist. **That
  test is what keeps the number down, not the number** — it held the floor for three
  releases while the ceiling was thirteen tokens away, and it is the whole defence now
  that the ceiling is further off.
- **The head stays within 4,500 tokens** — `SKILL.md`, `VERSIONS.md`, and the checklist
  up to the end of its *Every …* section. Every change pays it before the sections it
  fires, so it is the number paid most often, and a new pattern lands in it only through
  a `VERSIONS.md` row or an *Every* box.
- **Reach is reported, not budgeted.** Every document a project type can get to is a
  ceiling no build ever pays, because no project fires every trigger. `make tokens` ranks
  the heaviest documents on each reach path and marks whether every project of that type
  pays them, because **size alone does not say what is worth shrinking — size times how
  often it is read does.** How often is the maintainer's judgement; the report is what
  that judgement gets applied to.

**A budget number moves only in a commit that moves nothing else.** Three moved on
2026-08-18: the checklist and change numbers, then the floor. The reason is the same
each time — the corpus's promise to extract every recurring decision into a pattern costs
the paths about 125 tokens per pattern forever, and a fixed number and a growing corpus
cannot both hold. The corpus is the point. On 2026-10-31 the checklist and change
budgets became the trigger-section and head budgets, so a new pattern no longer moves a
number at all. Every number before and after, and the argument
behind each move, is in [VERIFICATION.md](VERIFICATION.md) *Budget decisions*. Raising one
to clear a red `make tokens` inside the change that blew it is the move this rule exists
to stop.

And two rules keep all of them down:

- **Rationale earns one sentence per rule.** The evidence is a URL under *Facts
  verified*, and the argument behind the decision belongs in
  [VERIFICATION.md](VERIFICATION.md) — that file is the record of *why* the corpus says
  what it says, and it is read by whoever is auditing a rule, not by whoever is
  following it. A document that re-litigates its own history bills every future reader
  for a debate that is already settled. **VERIFICATION.md is the sink, and it is free:**
  moving an argument there costs nothing on any read path.
- **Write to the reader's competence.** The reader is a capable Go engineer, not a blank
  slate, and every line spent on what it already knows is a line it pays to skip. The test
  for a snippet is one question: *would a competent engineer get this wrong from the rule
  sentence alone?* A jittered backoff, a `time.Timer` raced against `ctx.Done()`, a table
  test — no, so the contract is the payload and the body is overhead. `http.DefaultClient`
  having no timeout, `Do` returning `nil` for a 500, a nil `GetBody` replaying an empty
  body the server accepts — yes, so those stay in code. **The same test governs an
  anti-pattern list:** keep the ❌ that names something you would otherwise reach for
  (resty, viper, an icon font, Google Fonts) or carries a fact stated nowhere else; delete
  the ❌ that restates a rule the document already made, which is duplication inside a
  single read path and the kind that gets paid twice.

**Duplication is only expensive when both copies land in one context.** The three
checklists share hundreds of phrases and the three project-type documents share hundreds
more — that costs nothing, because no task ever reads two of them. Do not factor out a
shared file to fix it: an agent would then read two files for the same total, and a
checklist would stop standing on its own. Duplication *within* a read path — a pattern
restating what its project-type document already said — is the kind that gets paid twice
and the kind to hunt.

The budgets are shape rules, so a document over one is waivable on the record like any
other — but the waiver goes in [VERIFICATION.md](VERIFICATION.md), because the cost
lands on this repository rather than on a project built from it.

### Writing a checklist

**One box, one check.** A box that needs two answers is two boxes: a box holding six
conditions gets ticked while three of them fail. Where several checks share a narrower
scope inside a section, the scope is a bold bullet and the checks sit under it.

**A box names the check; its rule carries the conditions.** Where a box cites a rule,
checking the box means checking the rule: the interval, the status code and the
exception live there and nowhere else. A box that repeats them is a second copy to keep
in step, and the copy a reviewer passes while the rule fails.

**One section per topic, and the section is the trigger.** Its heading names the moment
in gerund form, so it reads as *when you are about to…* on the way in and *if the project
has…* on the way out; the line under it names the document and what is in it; the boxes
follow. A new pattern is not wired up until it has a section here — that is the check
that a document nothing points at cannot ship again. A section MAY carry no box, where
the document rules something no milestone can verify; say so in the section rather than
inventing a box to fill the shape.

Boxes that fire for every project of the type go under *Every …* at the top, ahead of the
triggers.

**Name documents as bare repository-root paths**, not as markdown links. The link syntax
spends a sixth of a router-sized table restating a path it just printed, an agent opens
either one the same way, and `make tokens` reads these paths to compute the reach path.

This guidance lives here rather than in the checklists themselves because it is an
instruction to whoever *adds* a box, and a checklist is paid in full by every project of
its type on every change. Guidance for authors belongs in the maintainer's file.

### Retiring a pattern

Documents arrive and never leave, and a corpus that only grows eventually costs
more to re-verify than it saves. Every pattern is a standing bill: a re-read
every ninety days, a place in the trigger table, and one more thing an agent may
have to hold. Retiring one is ordinary maintenance, not failure.

**Three signals. Any one is enough.**

1. **Its subject is gone.** The technology, the API, or the shape it describes is
   no longer in the stack. The rule has nothing left to govern.
2. **Nothing has reached it in a year.** Not one project hit its trigger, and the
   reference never exercised it. One project not reaching a pattern means nothing
   — that is *unexercised*, and it is normal. Every project missing it for a year
   is the signal.
3. **Another document now says the same thing.** Two documents on one subject is
   a collision waiting to happen; merge them and retire the loser.

**Tier 1 is retired only on signal 1.** A safety rule nobody happened to exercise
is not a safety rule nobody needs — disuse is never a reason to drop CSRF,
escaping, the SQLite pragmas, or a pin that names a security fix.

**Absorption is usually a rewrite, not a retirement.** When the standard library
starts doing what a pattern's dependency did, ask whether the rule still has
anything to say once stdlib does the work. Usually it does — the mechanism
changes, the document stays, and only its body is rewritten. Signal 1 applies
only to the pattern that existed solely to cover the gap.

**A half-removed pattern is worse than a kept one**, because a dangling link is a
dead end for an agent mid-task. Removing one is therefore a sweep, in this order:

1. **Write down why first**, as one ungraded line under *Known, not fixed* in
   [VERIFICATION.md](VERIFICATION.md) *Owed*; it moves
   onto the release page of the version that removes it. That entry is the tombstone —
   dated, and saying what replaced the document. There are no stub files; the release
   page is where a retired name stays findable.
2. **Move anything still true** to the document that now owns it. Retirement is
   not a way to lose a rule by accident.
3. **Delete the file, then sweep every consumer** — `git grep` its filename and
   fix each hit: this README's tree, the [`project-types/`](project-types/)
   trigger tables, the [`checklists/`](checklists/) boxes, cross-links in other
   patterns, and the reference implementation with its `SPEC.md`. `make structure`
   catches the tree on its own, so the grep is for the other five.
4. **Ship it as a breaking change.** The corpus loses a rule, so the commit
   carries `!` and the release is a major — the operations split was v3.0.0 for
   exactly this reason.
