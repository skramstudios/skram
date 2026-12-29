# How Skram works

Skram has no server and no database. One config file says what your projects
are, one JSON file holds the queue, and each job gets a directory of its own.
Every command reads and writes those files directly, so one queue is shared by
every shell, checkout, and agent on the machine with nothing to start first.

This page covers the behavior that `--help` cannot tell you: what is on disk,
when the processor runs, how an item that needs two resources is scheduled,
what a hold stops that a drain does not, what an ephemeral target really is,
what `--on-error stop` cancels, where estimates come from, and what `wait`
exits with.

- [A job on disk](#a-job-on-disk)
- [The event journal and `skram events`](#the-event-journal-and-skram-events)
- [The queue file](#the-queue-file)
- [The processor](#the-processor)
- [Which project a bare `skram run` means](#which-project-a-bare-skram-run-means)
- [Running in another checkout: `-C`](#running-in-another-checkout--c)
- [Skram's flags and the script's: the bare
  `--`](#skrams-flags-and-the-scripts-the-bare---)
- [Per-job variables: `--env`](#per-job-variables---env)
- [Lanes, and the rule for an item with two
  resources](#lanes-and-the-rule-for-an-item-with-two-resources)
- [Hold, drain, kill, cancel](#hold-drain-kill-cancel)
- [Ephemeral targets and `--now`](#ephemeral-targets-and---now)
- [Skipping a proof that already passed:
  `ledger:`](#skipping-a-proof-that-already-passed-ledger)
- [When a job fails: `--on-error`](#when-a-job-fails---on-error)
- [Estimates](#estimates)
- [Attaching, waiting, and exit codes](#attaching-waiting-and-exit-codes)
- [The TUI: `skram tui`](#the-tui-skram-tui)
- [The TUI's Visual tab](#the-tuis-visual-tab)
- [The dashboard](#the-dashboard)
- [The Visual on another screen](#the-visual-on-another-screen)
- [The metrics stack](#the-metrics-stack)

## A job on disk

An **item** is an entry in the queue that has not started. A **job** is that
item once it has: it has a process group, a directory, and an exit code.

Nothing a job's target starts outlives the job: when the target exits,
anything still in its process group is killed. A process that must outlive
the job starts in its own session or under a service manager.

Every job gets a directory named after its job id, under the logs directory
(`~/.local/share/skram/logs` unless `logs_dir` moves it):

```text
~/.local/share/skram/logs/J20260921_194852_f1fca4/
  raw.log        what the target printed, stdout and stderr interleaved,
                 with the exec line and the exit code around them
  events.jsonl   one JSON object per line: job_start, a log event per output
                 line (with its stream), job_end with status and duration
  status.json    the job's record: command, project, target, actor, PID,
                 checkout, when it was queued (queued_at), started, and
                 ended, exit code, duration, failure reason
  artifacts.tar.gz   the files the project's artifacts: globs matched and
                 the job wrote, when it has any (see config.md)
  nested/        a failed job's copies of the logs its output named
```

The job id is the date and time the job started plus a random suffix, so a
directory listing is in start order. Every command prints the whole id,
suffix included, and takes it back exactly: two jobs that start in the same
second differ only in the suffix. `explain`, `logs`, `wait`, and `kill` also
take the item id (`q_…`) and follow it to its job, whether the item is still in
the queue or already in its history. Secrets are redacted on the way into
`raw.log` and `events.jsonl`.

Those three files are the only place job output lives, and everything else
reads them (the artifacts archive is for you to unpack, `tar -xzf`):

```bash
skram logs J20260921_194852_f1fca4     # raw.log for one job
skram logs -F                          # follow the newest job's raw.log
skram logs <job-id> --json             # events.jsonl instead, one object per line
skram status                           # running and recent jobs, from status.json
skram explain <item-or-job>            # status, reason, stderr tail, what to run next; env, checkouts and rerun on any job
```

Nothing cleans them up on its own. `skram prune` removes old job directories,
artifacts archive included; a running job, a job the live queue still refers
to, and a directory with no readable `status.json` are always kept. Beyond the
age cutoffs, `retention.max_size` caps the total: the oldest completed jobs go
first, then the oldest failed ones.

### Logs a job names: `nested/`

A build often writes its own log and prints only where. When a line of a job's
output contains `(log: <path>)` and the job fails or is killed, Skram copies the
end of that file into `nested/` in the job directory, so the cause is still
there after the tool that wrote it has rotated it away:

```text
[build] ui failed (log: ~/build-logs/gradle-114252.log)
```

- `~` is the home directory of the machine that ran the job; a relative path is
  read from the folder the target runs in.
- The last 1MB of each of the first 10 distinct paths is kept, first mention
  first, without color codes, with the job's secrets blanked and with the same
  redaction of passwords and tokens as the job's own log.
- A log whose last line alone is over 1MB is skipped with a warning.
- A path that does not exist, or is not a regular file, is skipped with one
  warning in the job's log. A green job copies nothing.
- A job sent to a [runner](runners.md) brings its copies home.
- If a job with secrets or lane values is killed so hard that its own
  process cannot finish (`SIGKILL`, out of memory), nothing is copied: there is
  no longer anything that knows what to blank.
- A [workflow](config.md#workflows) job copies none.

`explain` shows each path with the tail of its copy, and `logs --nested` prints
one:

```bash
skram explain <item-or-job>            # includes each nested log's last lines
skram logs <job-id> --nested           # list them; print it when there is one
skram logs <job-id> --nested 2         # print the second
```

## The event journal and `skram events`

Each machine also keeps one journal of what happened, in order: an item
enqueued, started, cancelled, requeued or removed; a hold set or released; a
lane hold set, released or ended;
drain on or off; a job's start and end (status, exit code, duration, reason);
and any job output line that begins `::skram-event::` followed by one JSON
object, which becomes a `mark` entry carrying that object as `data`. It sits in
`journal/` beside `queue.json`, in 4 MiB segments of which the newest eight are
kept. Entries are one JSON object per line with a `seq`, a `ts` and the
`machine`.

Agent activity joins it too. Each time `skram events` reads the journal, it first
adds what is new in Claude Code's session transcripts on this machine: sessions,
prompts, slash commands, tool calls, subagents, background shells, skills and
turn ends, as names and short labels, never prompts, messages or tool output
(`agent.*` kinds; see [`agents:`](config.md#agents) to turn it off).

`skram events` reads it. Nothing is queued; it runs at once:

```bash
skram events --json                     # a recent window and the cursor after it
skram events --since 9f3a1c04d2be:1204 --json   # what is newer than that cursor
skram events --follow --json            # stream new entries, one JSON object per line
skram events --follow                   # the same stream as one compact line per entry
skram events                            # one compact line per entry, then "next: <cursor>"
```

The answer is `{entries, next, more}`. The cursor is opaque: pass the last
answer's `next` as `--since`. One answer holds at most `--limit` entries
(default 500, at most 5000) and 512 KiB; `more: true` says the cap cut it short,
so ask again at once. Nothing new returns an empty `entries` and the same
cursor. A cursor older than the journal keeps, or from a journal that began
again, exits 3 and prints `{"gone": true, "oldest": "<cursor>", "entries": [],
"next": "<cursor>"}`; start again from `oldest`.

## The queue file

The queue is one JSON file and a lock beside it:

```text
~/.local/share/skram/queue/
  queue.json            the queue: the holds, the processor's PID, every item
  queue.lock            the advisory lock taken before any read-then-write
  processor.lock        held by the processor for its whole life; a second one exits
  queue-processor.log   the processor's own output
  queue-history/        archived queues
```

`queue.json` holds the queue-wide failure policy, the hold if there is one,
the PID of the processor, and the items. Each item carries its id (`q_…`), the
project and target, the **actor** who enqueued it (a person, or an agent such
as `claude-code`), the lanes it occupies, its status, and once it has run, the
job id, the exit code, and the duration. A running item also carries its
`phase`, what its job is doing now (`running` here; a job sent to a runner
passes through more, see [runners](runners.md)). The actor is stamped at
enqueue time and passed down to the job, so `status.json` names whoever asked
for the work rather than the processor.

```bash
skram queue list            # one line per item: its id, its job id once started, the actor
skram queue list --json     # the file as stored, plus liveness and counts
```

Every command that changes the queue takes `queue.lock` first, and writes
`queue.json` by replacing it whole, so a concurrent reader never sees half a
queue. That is the entire concurrency mechanism.

When the queue is idle and has grown past 100 items, the next enqueue moves it
into `queue-history/` and starts a fresh one; `skram queue reset` does the same
on demand. Holds carry over. Archived items stay readable — `skram explain` looks in the history
as well as the live queue.

`skram queue add` writes an item into the file directly. Its argument is the
`skram` command line the processor should run, without the leading `skram`:

```bash
skram queue add "run --foreground apps test"
```

```text
Added item q_eb096823: run --foreground apps test
```

This is the low-level form of `skram run`, and `skram run` is almost always
what you want. An item added this way carries the actor, and nothing else: no
project, no target, and so no resource, no lane of its own, and no estimate.
It also starts no processor, so it sits pending until something else does —
the next `skram run`, `skram run -f`, or `skram wait`. An argument that is not
a `skram` command line fails the way `skram` would, with the message in
`queue-processor.log`.

## The processor

Nothing is installed and no daemon runs in the background waiting for work.
The first enqueue that finds no live processor starts one, detached from your
terminal, and says so:

```text
Queue processor started (PID 48138)
```

Its output goes to `queue-processor.log` in the queue directory — the reason a
job was cancelled, or the queue was left alone, is written there.

The processor is one loop. On each pass it takes the lock, re-reads the queue,
starts every item that can run now, then waits until a job finishes or five
seconds pass, whichever comes first. When nothing is running and nothing is
pending, it records a processor PID of `0` and exits. A machine that has
finished its work is left with no Skram process running.

Two enqueues at the same moment on an idle queue may both start a processor,
because neither can yet see the other's. The first to take `processor.lock`
is the processor; the other exits at once, before it reads the queue, so
there is never more than one scheduler and a lane never runs two jobs. A
processor also treats a lane as taken while the file shows a running item
there whose job is still alive, even one started by a processor that has
since died.

A processor that dies takes nothing with it: the items stay pending, and the
next enqueue starts a new one. `skram run -f` and `skram wait` also start one
if they find a pending item and no live processor, so blocking on an item can
never wait forever on a processor that is gone.

## Which project a bare `skram run` means

`skram run <project> <target>` never guesses. With the project left out,
Skram works it out in this order, and the first answer wins:

1. `--context <project>`, which beats everything below so that a script
   setting it is not surprised by where it is run from;
2. the project whose `path:` contains the current directory, or that the
   `repos:` entry for this checkout names (with `default:` breaking a tie
   between several);
3. the **active context**, the project last named by `skram context use`.

With none of the three, the run is refused and the message lists what to do.
A checkout that several projects apply to, with no `default:`, is refused the
same way, naming the candidates.

```bash
skram context list           # the projects, with the active one marked
skram context use apps       # set it
skram context current        # print it
```

The active context is a single line in `~/.config/skram/context.yaml`
(`$XDG_CONFIG_HOME/skram/context.yaml` when that is set). It is machine
state, not configuration: it is not part of the config file, it is not read
by anything else, and deleting the file just leaves you with no active
context. It is the fallback for working outside any checkout; inside one,
step 2 answers first and the active context is never consulted.

## Running in another checkout: `-C`

A project's `path:` is one checkout of its repo. Run from inside another one,
such as a worktree a coding agent is working in, a target runs there, with
no flag: the checkout you stand in is the place, the project is the recipe.

```bash
cd ../my-app--feature
skram run e2e -f                                 # the worktree's own Makefile, in the worktree
```

From the configured checkout, or from a directory that is not a checkout of
the project's repo, the run is in `path:` as always; being elsewhere is never
a refusal. To name the checkout explicitly, from anywhere, use
`-C, --checkout <dir>`. It always wins over the directory you are in, so it
is also the way back to `path:` from inside a worktree:

```bash
skram run my-app e2e -C ../my-app--feature -f   # the worktree's own Makefile, in the worktree
skram run -C ../my-app--feature my-app e2e      # -C may come before the project too
skram run my-app e2e -C ~/dev/my-app            # from a worktree: the configured checkout
```

The directory must be a checkout of the same repo as `path:`: another worktree
of it, a worktree inside it, or a second clone with the same origin (or covered
by the same `repos:` entry). A relative `-C` is resolved against the current
directory. Anything else is refused with a message naming the project's repo
and its configured path. A `-C` after a bare `--` is the target's own argument
and is passed through.

`-C` may be given more than once, one directory per repo, before or after the
project and target. Each is classified by the repo it is a checkout of: the
project's own repo sets the checkout as above, and the repo of one of the
project's [inputs](config.md#inputs) binds that input's variable to it. One
that is a checkout of neither is refused with a message naming the project's
repo and its input repos. Two for the same repo are refused with a message
naming the repo, since a job has one checkout of each; naming one directory
twice is the same as naming it once.

Inputs follow the directory you stand in too: in a worktree of an input's
repo, that input binds to the worktree unless a `-C` names another checkout
of the same repo. An input nothing binds is its repo's default checkout. The
child gets each input variable and `SKRAM_INPUT_<VAR>_DEFAULT`, and the stored
command carries a `-C <path>` for the project's checkout (when off `path:`)
and for each input off its default, so the queued child resolves the same
directories.

```bash
cd ../my-lib--feature
skram run my-app build -f                               # LIB_DIR is this worktree
skram run my-app test -C ../my-lib--x -C ../my-e2e--x   # two inputs, from anywhere
```

The checkout's own backend file is the one used, at the same place relative to
the checkout as the configured file is to `path:`; a project at a subdirectory
of its repo runs in the same subdirectory of the checkout. So a target that
exists only in the worktree's Makefile runs, one missing there is refused
naming that file, and a checkout without the file at all is an error naming
the checkout. `expose:` and `ephemeral:` apply by name, and an ephemeral target
runs immediately in the checkout. `-C` at the configured path is simply an
ordinary run.

`skram discover` resolves the same way. In a worktree it reads the
worktree's own file for that repo's projects, so a target only that branch
has is listed, and it prints the checkout it read from; `discover --json`
gives it as `checkout`, with `path` and `file` the checkout's. `discover -C
<dir>` names the checkout explicitly, once per repo, and each project reads
the one that is its checkout. The MCP [`discover`](mcp.md#discover) tool never
follows a directory: it reads the configured `path:` unless its `checkout` or
`checkouts` names another. The `skram://projects/<name>` resource always reads
the configured `path:`.

`skram workflow run` follows the checkout step by step: a step runs there when
its project's repo is the checkout's, and in its `path:` otherwise, and each
step's inputs follow the same `-C` list and directory as a `skram run` of
that project would (see [workflows](config.md#workflows)).

A checkout is a place, not a separate queue: the job takes the project's lanes
like any other, and it shares the target's estimate history. It is recorded on
the queue item, in `status.json`, and in every `--json` report that names the
job or item (`run`, `status`, `queue list`, `wait`, `logs`, `explain`) as
`checkout`, the checkout's absolute path. The field is absent when the job ran
in the configured path. The stored command carries `-C <path>` too, so it is
the command the processor ran and the re-run `explain` suggests.

Human output names the checkout by its directory name after the project and
target, `my-app/e2e (my-app--feature)`, in `status`, `queue list`, `logs -F`,
`explain`, `skram tui`, and the dashboard; a job in the configured path shows
nothing extra. Each [input](config.md#inputs) off its default follows, by its
directory name: `my-app/e2e (my-app--feature, my-lib--x)`. Inputs are
recorded as `inputs` beside `checkout` on the item, in `status.json`, and in
the same reports, each with the commit it was on at enqueue (`head`) and at
start (`head_at_start`); a job whose input moved in between runs anyway,
with a warning in its log ([inputs](config.md#inputs)).

If the checkout is gone when the job's turn comes (the worktree was removed
while the item waited), the job fails without running, with the reason
`checkout_removed`, and `explain` suggests re-running it with `-C` in another
checkout or in the configured path. An input's directory gone at that point
fails the job the same way, naming the input's variable. It is a failure
like any other, so `--on-error stop` cancels the rest of its lanes. A
checkout removed while its job is running is simply that job's own failure.

## Skram's flags and the script's: the bare `--`

Skram reads its own flags before the project or after the target, in either
form (`--env A=1` or `--env=A=1`), up to a bare `--`. Everything else, and
everything from the `--` on, goes to the target as you typed it, the `--`
included:

```bash
skram run my-app test --need-greens=2 --json -- --scope=auth --json   # the second --json is the script's
```

`-C` also takes its directory attached (`-Cdir`, `-C=dir`), so a target's own
argument spelled that way goes after a `--`. A `skram run -- <project> <target>
-f` is refused: a flag of Skram's behind a leading `--` is read by nobody.

Skram's flags are `-f`/`--foreground`, `--now`, `--json`, `--on-error`,
`-C`/`--checkout`, `--env`, `--secret`, `--runner`, and `--need-greens`, plus
`--force` on a target in [`ledger:`](config.md#ledger) (elsewhere a `--force`
after the target is the script's). A flag that takes one value and is given
twice keeps the last. When the script's arguments end in `--json` or `-f`,
`run` says on stderr that they went to the script, since they were most likely
meant for Skram. The MCP `run` tool reads its [`args`](mcp.md#run) the same
way.

## Per-job variables: `--env`

`--env NAME=VALUE` sets a variable for one job and no other, so a single run
can change a setting without editing a file every queued job behind it reads:

```bash
skram run my-app test auth --env E2E_GREP=login --env E2E_TEST_TIMEOUT=180000 -f
skram run --env LOG_LEVEL=debug my-app build   # before the project works too
```

It repeats, before or after the project and target, and applies to queued,
attached (`-f`), and ephemeral runs alike. The last value for a name wins; a
value may itself contain `=`. The variables are set last, after the
environment the job inherits, the project's [`env:`](config.md#env), and its
inputs, so a per-run value beats a configured one of the same name. An
`--env` after a bare `--` is the target's own argument and is passed through.

`--env` is for settings, not credentials: its values are stored with the item.
When a value is one skram-vault has handed out, or looks like a key or token,
`run` still queues the job but warns (a stderr line, or a `warnings` array in
`--json` and MCP `run`) naming the variable and pointing to
[`--secret`](#secrets-for-one-job---secret). Explain's re-run line repeats the
job's `--secret` names beside its `--env` flags.

A value with no `=`, an empty name, or a name that is not an environment
name (`^[A-Za-z_][A-Za-z0-9_]*$`) is refused, naming the argument, before
anything is queued. So is a variable that is one of the project's
[inputs](config.md#inputs), or its `SKRAM_INPUT_<VAR>_DEFAULT`: an input moves
only with `-C`, and the message says so.

The variables are recorded as `env` on the queue item, in `status.json`, on
the `job_start` and `job_end` events, and in every `--json` report that names
the job or item (`run`, `status`, `queue list`, `wait`, `logs`, `explain`),
so anyone reading the job can tell what it was given. The field is absent
when no `--env` was passed. The stored command never carries them: the
queued child reads them from its item. They take no part in lanes or
estimate keys, so a job with `--env` shares its target's history.

### Secrets for one job: `--secret`

`--secret NAMESPACE/NAME` gives one job a secret by name, on top of the
project's [`secrets:`](config.md#secrets). It repeats, before or after the
project and target, is read on the machine that queues the job, and is
exported to the target under `NAME`; the value is never stored (see
[`secrets:`](config.md#secrets)). A name that is also an `--env` key is
refused. Pass the name only; a value never belongs on the command line.

## Lanes, and the rule for an item with two resources

A **resource** is the shared thing a project's targets must not run against
concurrently — a Docker daemon, a local cluster, a port. A project declares
one or more, and each one is a **lane**: a single-file line of items, one
running job at a time.

```yaml
projects:
  my-app:
    resource: [docker, cluster]   # this project needs both
  other-app:
    resource: [cluster]
  docker-app:
    resource: docker
```

With no `resource:`, a project gets a lane named after itself. Two projects
that name the same resource share its lane and take turns; two projects with
nothing in common run at the same time.

An item may run when it is at the head of **every** lane it names and none of
those lanes is busy. Both halves matter:

- A job in the `cluster` lane blocks `my-app`, because `my-app` needs
  `cluster` as well as `docker`.
- While `my-app` waits, it holds its place in `docker` too. An item behind it
  that only needs `docker` waits as well, even though `docker` is free.

That second part is deliberate. A pending item blocks its lanes for everything
behind it, which keeps each lane in order and stops a two-resource item from
being overtaken forever by single-resource work.

A workflow (`skram workflow run`) is one item under this rule. It names every
lane its steps' projects declare, waits for all of them, and holds all of
them until its last step ends, so a step never runs beside a queued job on a
resource the step's project protects. `skram status` shows it as
`_workflow/<name>` with its lanes.

`skram status` shows a Lanes block whenever there is more than one lane, with
what is running and what is queued in each. A lane can also be addressed
directly:

```bash
skram wait --resource cluster     # block until that lane is empty
skram kill --resource cluster     # kill whatever is running in it
```

A job sent to a runner is not in the resource's lane here: it waits in that
runner's own lane, `<resource>@<runner>` (`cluster@studio`), so a local job
and a sent job on one resource run at once, and two jobs sent to one runner
take turns. `--resource cluster@studio` addresses that lane. On the machine
that has the resource, a lease keeps its own jobs and the jobs sent to it from
overlapping; a local item waits while a job sent from another machine holds
the lease. See [Sharing a resource with the
runner](runners.md#sharing-a-resource-with-the-runner).

## Hold, drain, kill, cancel

Four different things stop work, and they are not interchangeable.

| | What it stops | What it lets finish | How it ends |
|---|---|---|---|
| `skram hold` | the whole queue, for everyone | the running jobs | only `skram release` |
| `skram hold --lane` | one lane, for everyone but its owner | the running jobs, and the owner's | by itself at its end, or `skram release --lane` |
| `skram queue drain` | the processor starting anything new | the running jobs | the next enqueue |
| `skram kill` | one running job | nothing | — |
| `skram queue cancel` | one pending item | — | — |

**A hold** stops the queue for everyone until it is lifted. The jobs already
running finish; nothing else starts. New items still queue normally, and
whoever enqueues one is told why they are waiting:

```bash
skram hold --reason "upgrading the cluster"
skram release
```

```text
Queued my-app/test (item q_83a39d9f, 1 pending)
HELD by alice: upgrading the cluster — starts after 'skram release'
```

With `--json`, the same enqueue reports `"held": true` and the hold's actor,
reason, and start time, so an agent can back off rather than block.

Nothing bypasses a hold. `skram run`, `skram run -f`, and `skram wait` will not
start a processor while one stands, and a running processor exits at its next
pass; the hold is stored in `queue.json`, so it outlives that processor and any
reboot. `skram release` clears it and starts a processor again if anything is
pending.

**A lane hold** keeps one lane for one owner's jobs until a set time. Use it
when a run needs what is on a shared resource to stay as it is, such as the
image it is measuring, while other people and agents go on queueing work:

```bash
export SKRAM_ACTOR=ui-eval
skram hold --lane cluster --for 40m --reason "measuring the ui image"
skram run my-app test                 # the owner's own jobs run
skram release --lane cluster          # done early
```

Anyone else who enqueues on that lane meanwhile is told:

```text
Queued my-app/deploy (item q_5c0e77d1, 1 pending)
HELD: lane cluster held by ui-eval until 15:10:00 (39m left): measuring the ui image — starts by itself when the hold ends
```

- **The owner** is an actor name: yours (`SKRAM_ACTOR`, else your login), or
  the one `--owner` gives. A job is the owner's when it was queued under that
  name. `claude-code` and `cursor` are refused, because every session of those
  tools has the same name: give each run its own `SKRAM_ACTOR`.
- **The end** is required: `--for 40m`, or `--until` with a clock time
  (`15:10`, its next occurrence) or an RFC 3339 time, at most 4 hours away. The
  owner runs `skram hold --lane` again to change the reason or the end. At the
  end, what waited starts with nobody doing anything, so a session that died
  never keeps a lane for good.
- **Releasing it** is the owner's. `skram release --lane <lane> --force` lifts
  someone else's, and is meant for a person.
- **The lane** is a name `skram wait --resource` takes: a resource, or
  `<resource>@<runner>` for jobs sent to a [runner](runners.md). An item that
  needs several lanes waits while any of them is held by someone else, and
  later items on its other lanes may go ahead of it. A failure under
  `--on-error stop` leaves a waiting item in the queue.
- **While you hold a lane**, queue your own jobs from a shell that has the
  owner's name: `SKRAM_ACTOR=ui-eval skram run …`. An export does not carry to
  another shell, and an MCP server takes its actor from the environment it was
  started in.
- With `--json` the enqueue reports `"held": true` and a `hold` with the
  `lane`, `owner`, `reason` and `until`; `skram status` lists every lane hold,
  as `lane_holds` with `--json`.

A lane hold is about this machine's queue only. A job sent here from another
machine's queue still runs, and an ephemeral target never waits. A `skram hold`
on the whole queue stops the owner's jobs too.

**A drain** is the one-shot version: the processor finishes the jobs it is
running, starts nothing new, and exits. Pending items stay queued and the flag
is consumed as the processor goes, so the very next enqueue starts a processor
and the queue picks up where it left off. Use a drain to stop the machine
doing work now; use a hold when nobody else should start work either.

**A kill** ends one running job. Skram sends SIGTERM to the job's whole
process group — the script and everything it started — and follows with
SIGKILL if it is still alive after the grace period. It takes the job id or
the item id; with no argument it kills the single running job, or lists them
and asks you to choose. A pending item has no job to kill, so
`skram kill q_866bfad7` refuses and names `skram queue cancel q_866bfad7`; a
job that already finished is refused too, naming how it ended.

**A cancel** withdraws pending items, which never started and have no job
directory:

```bash
skram queue cancel q_866bfad7      # one item
skram queue clear                  # every pending item
```

Over MCP, the [`cancel` tool](mcp.md#cancel) withdraws one item the same way.

## Ephemeral targets and `--now`

A target listed in a project's `ephemeral:` is one the author has declared
read-only — a `status`, a `logs`, a `ps`. It runs immediately, in your
terminal, with no lane, no item, and no job directory, and exits with the
script's own code. Because it never touches the queue, a hold does not
affect it.

```yaml
projects:
  my-app:
    ephemeral: [status]   # read-only targets, declared by you
```

```bash
skram run my-app status     # runs now; nothing is queued, nothing is logged
```

`--now` is not a way around the queue. On an ephemeral target it changes
nothing, because such a target already runs immediately. On anything else it
is an error:

```text
Error: target "test" is not ephemeral; use -f to attach to the queue,
or add it to ephemeral: in the project config
```

So `--now` is only ever a statement of intent: it says "I expect this to be
free", and Skram tells you when you are wrong instead of running a build
beside someone else's.

## Skipping a proof that already passed: `ledger:`

A project lists its proof targets under [`ledger:`](config.md#ledger). For
those targets alone, Skram remembers each green job and skips a request to
prove the same thing again:

```bash
skram run my-app test --scope=auth --json   # queued; exits 0: recorded green
skram run my-app test --scope=auth --json   # not queued: {"skipped": true, "job_id": "J…", "age": "12m", …}
skram run my-app test --scope=auth --force  # queued anyway
```

The key is what the job tested and how: the git tree (`HEAD^{tree}`) of the
job's checkout and of each of the project's [inputs](config.md#inputs), read
when the job starts, then the project, the target, and its arguments. The
arguments keep the order you gave them; only Skram's own flags are left out
([those before a bare `--`](#skrams-flags-and-the-scripts-the-bare---)). So the same commit in another worktree, on a
runner, or with its own `--env`, is the same key; a new commit in the
checkout or in an input, or different arguments, is a new one. A target with
[`ledger_trees:`](config.md#ledger_trees) is keyed on the named paths of the
checkout instead of its whole tree. Unlike an
[estimate](#estimates) key, flags are not sorted: `--grep A --project B` and
`--project A --grep B` test different things. The same arguments in another
order are another key too, which costs at most one extra run, never a wrong
skip.

A job is recorded green when it exits 0 and every tree was clean when it
started: no uncommitted change and no untracked file that is not ignored, in
the checkout or inside any git submodule initialized in it. A
job whose script fails on clean trees is recorded red; a killed or cancelled
job, or one whose runner was lost, is neither. So is a job that failed with an
environment reason (`disk_full`, `docker_down`, `missing_tool`,
`missing_secret`, `missing_credentials`, `setup_failed`, `start_failed`), whether Skram found it before the target
started or the classifier read it in the job's output: the machine was unfit,
not the branch, so the key's streak and flakes stay as they were and `skram
explain`'s `ledger` section says nothing was recorded. Fix the machine, then
send the same line again. A run whose trees are not
clean says so on stderr when it is queued, and is never skipped. A job sent
to a [runner](runners.md) is recorded here, on the machine that holds the
queue, like a local one, so a green on either machine skips the other's
request.

A skipped run takes no queue slot and no lease, and a hold does not stop it,
because nothing reaches the queue. Its `--json` report (the same from the
MCP `run` tool) names the green job (`job_id`), when it passed (`green_at`,
`age_seconds`), the trees, and three commands: `wait`, which exits 0 at once
with that job's code; `explain`, whose `ledger` section shows the trees, the
key's newest green and its age (`green_at`, `age`), and why a run of that key
is skipped; and `force`, the same run with `--force`.

`--force` goes anywhere before a bare `--`, before the project or after the
target. On a target not on the ledger a `--force` after the target is the
target's own argument, as it always was. Greens never expire: use `--force`
when something the key cannot see has changed, such as a base image, a tool
version, or the environment.

A job's outcome is in the ledger before its `status.json` says it finished,
so `skram wait <job>` and `run -f` return only once a run of the same key
would see it.

A green outlives its job directory. [`skram prune`](#a-job-on-disk)
removes old job directories (by default those older than 720 hours), and the
ledger keeps the green: the same run is still skipped and names that job, but
`skram wait` and `skram explain` on its id then fail, because the job's files
are gone. `--force` re-proves the key and gives it a job you can read.

### Consecutive greens and flakes: `--need-greens`

A run is skipped when its key's greens since its last red reach a count: 1
by default, N with `--need-greens=N` (MCP `need_greens`). A red resets the
count, so a plain run after a red runs again even though the key passed
before it. Each `run` queues at most one job; for a gate of two greens, run
the same line again after each job until it is skipped:

```bash
skram run --need-greens=2 my-app test --json   # 0 of 2: queued
skram run --need-greens=2 my-app test --json   # 1 of 2: queued
skram run --need-greens=2 my-app test --json   # skipped: "greens": 2, "green_jobs": ["J…", "J…"]
```

Jobs of the key that are still pending or running count toward the gate. A
run is queued only while the key's greens plus its in-flight jobs are short
of N; otherwise nothing is queued and `run` exits 0 with `in_flight: true`,
`in_flight_items` (each with its `item_id`, its `job_id` once it runs, its
`status`, and a `wait` command), and `wait` for the oldest. With
`--need-greens=2` and no greens, two sends at once both queue (say one with
`--runner` and one local, since the runner is not part of the key) and a
third is in flight. With no `--need-greens`, one job in flight is enough.
`run -f` on an in-flight key follows the oldest of those jobs instead of
queueing another, and exits with its code. `--force` queues one more anyway.

Asking again once the count is met, or while it is in flight, never adds a
job, so a gate can be re-sent safely, after a lost session for example.
`--need-greens` goes where `--force` does; on a target off the ledger it is
refused, wherever it sits before a bare `--`. Every other argument stays in the key, so a green of
`test --fast` never counts toward a gate on `test`.

A red right after a green on the same key is a **flake**: it broke a streak,
so the same trees, target, and args both passed and failed. A red after a
red is not another flake: a failure that repeats is a regression, and only
the red that ended the streak counts. A run queued while the key's streak is
broken says so on stderr, a skip report counts the key's flakes (`flakes`),
and `skram explain` on any job of the key lists them (`ledger.flakes`: job id
and when; `ledger.flake` on the red itself).

The lines `run` prints to stderr about a queued run (a dirty tree, so its
green is not recorded; the count toward `--need-greens`; a broken streak) are
also `notes` in `run --json` and the MCP result, `[]` when there are none.

### Reporting what a job tested: `SKRAM_TESTED_TREES`

The checkout's trees are not always what a job tested: a test against a
running cluster tests the images deployed there, which may have been built
from an older commit. A ledgered job finds a file path in
`SKRAM_TESTED_TREES` and may write one line per tree it tested:

```bash
echo "spec $(git rev-parse 'HEAD^{tree}')" >> "$SKRAM_TESTED_TREES"
echo "api 3f9c…e1 dirty" >> "$SKRAM_TESTED_TREES"   # an image built with uncommitted changes
```

Each line is `<label> <tree-hash>`, with ` dirty` after the hash for a tree
that had uncommitted changes; blank lines and `#` comments are skipped. The
file lives in the job's directory, and a runner's comes home with the job.
Skram reads it when the job ends:

- No file, or no lines: the key is the checkout's and inputs' trees.
- Lines: they replace those trees in the key. When every reported tree is
  one the job started on, the outcome is also recorded under the start
  trees, so the next identical run is skipped. When one is not (images
  older than the checkout), it is recorded only under the reported trees,
  and a run of the checkout's trees is never skipped by it.
- A `dirty` line, or a line of any other shape, records nothing.

The start trees must still be clean for anything to be recorded. Write the
report before the tests start, so a red is recorded under what it tested.

## When a job fails: `--on-error`

When a job fails, the policy on its item decides what happens to the items
still waiting. `--on-error stop` is the default; `--on-error continue` leaves
the queue alone.

```bash
skram run my-app build --on-error continue
```

`stop` cancels the pending items in the **lanes of the failed item** — that
means every project sharing those resources, and only those lanes. It is not
scoped to the project. Given the three projects above, with `other-app/fail`
running in `cluster` and three items behind it:

| Item | Lanes | After `other-app/fail` fails |
|---|---|---|
| `my-app/test` | cluster, docker | cancelled — shares `cluster` |
| `other-app/test` | cluster | cancelled — shares `cluster` |
| `docker-app/test` | docker | runs — shares no lane with the failure |

`continue` is two-way: set it on a still-pending item — the deploy queued
behind a deliberately red run — and that item is indifferent to a `stop`
failure ahead of it in its lane too, so it is not cancelled. A pending item
with no `--on-error` of its own, and one enqueued outside any project, still
follow the queue default and are cancelled as above.

An item that another owner's [lane hold](#hold-drain-kill-cancel) is keeping
waiting is not cancelled either: it was passed over, not queued behind the job
that failed.

A cancelled item records what cancelled it, so `skram queue list`, `skram wait`,
and `skram explain` all say "after failure of q_…" rather than leaving you to
guess. After a failure, `skram explain` is the fastest way back: it prints the
status, the classified reason, the tail of stderr, and the commands to run
next.

## Estimates

Estimates are read out of the `status.json` files of past jobs. There is no
separate database, so deleting a job directory (or letting `skram prune` do it)
also removes it from the history.

A run is keyed by an array: the project, the target, then the arguments you
passed, then the flags, sorted so that `--a --b` and `--b --a` share a history.
A lookup tries the whole key, then drops one element at a time, down to the
project alone:

```bash
skram estimate my-app build              # key [my-app, build]
skram estimate my-app build --scope api  # a new flag combination
skram estimate my-app deploy             # a target that has never run
```

```text
key: [my-app, build, api, --scope]
estimate: ~2s  (from 2 runs · target; matched [my-app, build]; local samples; last run 11s ago)
```

So a flag combination you have never used inherits the target's history, and a
brand new target inherits the project's. `skram estimate` always prints which
key it matched, so you can see how specific the answer is.

Each sample also records the [runner](runners.md) its job was sent to. The
runner is not part of the key, but at each level a lookup prefers the machine
the job will run on: a job sent to a runner uses that runner's samples when
there is at least one, a job that runs here uses the local samples the same
way, and either takes all samples when its own machine has none. So a cold
runner that takes an hour is not judged by a warm machine's 28 minutes once it
has run the target, and a runner that never has still gets a number. A flag
combination new to a runner inherits that runner's history for the target.

```bash
skram estimate my-app build --runner studio   # a job sent to runner studio
skram estimate my-app build --runner local    # a job run here
```

With no `--runner`, `estimate` asks about the machine `skram run` would use:
the project's `runner:`, else this one. The text names the samples used (`runner
studio's samples`, `local samples`, or `all samples`), and `--json` carries
`runner` and `estimate_samples_from` (`runner`, `local`, or `all`).

Like `skram run`, `estimate` takes the project from the current directory (or
`--context`) when you leave it out, and `--json` prints the whole answer — key,
matched key, and the estimate in seconds — as one object:

```bash
skram estimate build                     # project from the current directory
skram estimate --context my-app build    # or named explicitly
skram estimate my-app build --json       # machine-readable
```

The number itself is a weighted average over the ten most recent runs, which
follows a machine that got faster without letting one outlier dominate. Only
runs that count are used:

- failed and killed runs are never used — a build that crashed after three
  seconds says nothing about a real one;
- samples older than 30 days are ignored;
- Skram's own flags (`-f`, `--now`, `-C` with its directory, and `--env` with
  its value) never become part of a key, so attaching to a job, running it
  in another checkout, or giving it its own variables does not fragment its
  history.

The same estimate, for the job's own runner, appears at enqueue, as the
remaining time in `skram status` and the `skram logs -F` header, as the queue
and lane ETAs, in the TUI and the dashboard, and as the deadline behind `skram
wait --timeout auto`.

## Attaching, waiting, and exit codes

`skram run` returns as soon as the item is queued. Two ways to block on it:

```bash
skram run my-app build -f          # enqueue, then attach: stream the job's output
skram wait q_866bfad7              # block on an item or a job already queued
skram wait --last                  # the most recently enqueued item
skram wait --queue --timeout auto  # until nothing is pending or running
```

`-f` does not jump the queue. The item is queued exactly as it would be; your
terminal just follows the job once it starts. Ctrl-C detaches the terminal and
leaves the job running — Skram prints how to get back to it.

`--timeout auto` is twice the estimate, never less than ten minutes (ten
minutes with no history at all). The deadline it chose is printed to stderr,
and reported as `timeout_seconds` with `--json`.

Both `run -f` and `wait` exit with the job's own exit code, so they can be used
directly in a script. Four other codes are Skram's own:

| Exit code | Meaning |
|---|---|
| the job's | the target ran and this is what it returned |
| 124 | `--timeout` elapsed first; the job may still be running |
| 125 | the item was cancelled before it ever ran |
| 137 | the job is recorded as killed |
| 1 | the job ended in a state Skram could not read |

A timeout is worth distinguishing from a failure: the item may simply be
behind a hold, and on a timeout `wait` says so, naming who holds the queue (or
the lane, and until when) and why. A job you stop with `skram kill` is recorded as killed, with exit code
137, in its `status.json` and its queue item, so `status`, `queue list`,
`explain`, and `wait` all say `killed`, and `wait` and `run -f` exit 137 for
it. A job any other signal ends — the kernel's out-of-memory killer, a `kill`
from another shell — is recorded the same way, with `reason: signal` and the
signal's name (`SIGKILL`) as `reason_detail`, which `skram explain` shows. A
target that exits 137 on its own is a plain failure.

## The TUI: `skram tui`

Five tabs, switched with `1` to `5`, `Tab`, or `Ctrl`+arrows (on Launch, `Tab`
moves between its lists); `?` lists the keys of the one you are on. Every tab
fits the pane it is in: a narrow pane drops the less important columns and
shortens long names, and never cuts a word. A log is never shortened: its lines
wrap to the pane.

| Tab | Shows |
|---|---|
| `1` Jobs | the running jobs (they scroll past about a third of the tab), the selected job's log as it is written, and the last three finished; `l` opens a log that output names as `(log: <path>)` |
| `2` History | every finished job, the last to finish first; type to filter, a failed job's reason on its row (shortened in a narrow pane), `Enter` for its log |
| `3` Queue | what waits and who sent it, and a line per lane that is held (owner, time left, reason) or has `lane_values_shown:` values (each `KEY=value`, the job that wrote it and its checkout); reorder, remove, drain; `h` holds one lane or all of them, `r` releases |
| `4` Visual | the same machine as a picture: a race, an office, a harbor or a space war (below) |
| `5` Launch | pick a project, a target and its arguments, and queue it |

Launch's args field takes what `skram run` takes after the target: `--env`,
`--secret`, `-C`, `--on-error`, `--need-greens`, `--force` and `--runner`, with a
bare `--` ending them; the rest goes to the script. It is split at spaces and
only `"double quotes"` group: an open one, an empty `""`, and a `'` that opens a
word or follows `=` are refused (one inside a word, or inside double quotes, is
typed as it stands). An unquoted `~` or `~/…` is your home, as in a shell. The
footer shows the run as it would be queued, or why it is refused, and `Enter`
checks it again: a green ledger key is skipped there, as on the command line.
`-f` and `--json` are refused, and so are args that would turn an ephemeral
target into another one (`db` with `reset`, beside a `db-reset`).

## The TUI's Visual tab

A picture of the machine at work, in any size of pane, in one of four themes. The
race is a road at dusk, the office one open floor, the harbor a bay of
lighthouses and boats, and the space war a fight with your queue as the enemy
fleet. It shows and does nothing else: no key on it changes the queue.

`t` on the Visual tab turns to the next theme, in full screen too, and Skram
remembers the pick on this machine (`tui-state.json` in its data directory,
`~/.local/share/skram`). The first time, it is the race. To see one theme for a
single run, which neither reads nor changes the remembered pick:

```bash
skram tui --visual --theme race
skram tui --visual --theme office
skram tui --visual --theme harbor
skram tui --visual --theme spacewar
```

### Colors

Color says who and where, by the same rules in all four themes.

- **An agent** has a color of its own, two agents in one repo included. Its
  subagents and the jobs it sent wear it. In the space war, a job's sender shows
  on the fighter that takes the job on. A job no agent sent, from a shell or by
  Skram itself, is silver, and so is every job with `agents.transcripts: false` in the [config](config.md).
  A new job is silver for a few seconds, until Skram has read which agent sent
  it.
- **A lane** has a paler color of its own, the same whoever sent the job. Its row
  in the key wears it, and so does an accent on its jobs. A failed or killed job
  shows only how it ended. The accent is:
  - in the race, the band over a car (the tail, on the smallest car)
  - in the office, a courier's cap
  - in the harbor, a cargo boat's cabin
  - in the space war, an enemy ship's guns and burn
- **Green** is a pass and **red** a failure. **Amber** is an open question and
  nothing else. **Soft blue** is an agent that has just finished, and **gray** a
  killed job or an agent long finished.

An agent's color is its hue, a lane's paler one its tint. Each theme paints
these in shades of its own, and what a color means stays the same. There are
seven hues for agents and eight tints for lanes, so with more of either some
share one. On a 256-color terminal two agents, or two lanes, may look alike once
there are more than five.

### The race

The road is seen from the side.

- **Cars** are jobs, one each, and all of them drive. Those in the pack on the
  left are waiting. Cars of one lane keep the order they start in, the next one
  nearest the front; cars of different lanes pass each other. More than fit
  become a number at the back.
- **Out ahead of the pack** are the running jobs: a car is as far on its way to
  the arch as the job is through its usual duration, give or take a quarter of
  the car's length. A car takes any lane painted on the road that is free, and
  goes round a slower one; only the far one is spoken for, while a city bus is
  out. With many jobs, running or waiting, or many subagents, the cars get
  smaller, so that all of them show.
- **A new job** drives up an on-ramp and joins the back of the pack. One that
  starts before a ramp has come by drives in from the left.
- **A job sent to a runner** rides at the back of the pack while it is sent and
  prepared, and goes out ahead once it runs there.
- **At the arch** a green flash is a pass. A car that stays there in a steady
  light is a job past its usual duration.
- **Today's score** is the crowd on the sidewalk at the arch, which grows with
  each job that passes and loses a block at each failure, and a billboard that
  passes now and then with one of the last few finished jobs, framed green for a
  pass and red for a failure. Today begins at midnight, or when work comes back
  after a night, whichever is later.
- **A car that turns red** is a failed job: it rolls off the road and slides out
  of the picture, an ambulance comes through the traffic, and an orange tow truck
  rides behind the pack with the wreck. The truck leaves once that lane starts a
  job, after at least a minute, or after five minutes. A number on its bed counts
  more wrecks than there are trucks. Open the tab after a failure and the truck
  is there too, while it would still be out.
- **A gray car that pulls over** is a job that was killed. It slides out of the
  picture too, and nothing comes for it.
- **A black and white cop car ahead of the pack** is a held queue: nobody passes
  it, while running jobs drive on ahead. It takes an exit once the queue is
  released.
- **Striped barriers on the verge** are a draining queue: nothing new starts.
- **A street sweeper** is a maintenance job (`skram maintain`), waiting in the
  pack or out ahead like any job.
- **A delivery scooter** that pulls up below a building is your own prompt to
  that agent. Skram reads only when you sent it, never what it said.
- **Buildings** are Claude Code agents working on this machine, each under its
  name. A lit window is a running subagent, and the brightest one a skill in
  use; a short pane has no windows. A few dim windows that stand for nothing go
  on and off now and then.
- **The light on a building's spire** says how its agent is doing: green while
  it works, dim green while it waits on background work (subagents, or a shell
  command left running), soft blue for ten minutes once it has finished, then
  gray. The building leaves an hour after its turn ended.
- **An amber disc in the sky**, with the "cool S" in it, is an agent with a
  question box or a plan approval open, waiting for you; its building throws a
  beam up to it where there is sky enough, and else the disc sits on the spire.
  It stays until you answer, for up to four hours. Nothing blinks or pulses. A question typed as
  plain text looks finished, and a permission prompt looks like work.
- **More agents than fit:** those asking come first, then those at work, and the
  rest are counted. Skram learns of agents from Claude Code's session
  transcripts and keeps names and states, never what was said;
  `agents.transcripts: false` in the [config](config.md) turns that off, and the
  buildings go.
- **City vehicles** are those subagents again, out on the road, each with a
  light bar in its agent's color. One drives in from the left when its subagent
  starts and leaves when it is done, and it is livelier while the subagent runs
  tools than while it waits.
  - A **city bus** is an `Explore` subagent. It keeps to the far lane, which the
    cars leave to it. It runs express while its tools run; while it waits it
    pulls in at one bus stop after another. An express that comes up behind a
    waiting bus pulls out into the next lane, gets by and goes back in.
  - A **helicopter** is a `Plan` subagent: it hovers over the pack and, while its
    tools run, sweeps out ahead and back.
  - A **cop car** is a reviewer (any type with "review" in its name): it tails one
    of its agent's cars and now and then pulls alongside. With none on the road
    it roams.
  - A **van** is a `general-purpose` subagent, a **motorcycle** any other type.
- **The key** says what the cars are, one row a lane, in the lane's color,
  under the picture, or beside it in a short pane: the lane, what runs, the time
  it has taken against its usual duration, how many wait and what is next, how
  the lane's last job ended, and who sent the running one (the Claude Code agent
  where it can be told, else whoever enqueued it). With nothing running the row
  says how the last job ended and who sent that one. A smaller pane says less:
  the lane and what runs stay longest, and lanes with no row to stand on are
  counted, those with a running job being the last to lose theirs. A very narrow
  short pane has no key.
  Each Claude Code agent has a row under the lanes': whether it is working,
  waiting, finished or asking you something and for how long, the skill it uses,
  its subagents by type and how many of its jobs wait or run. Where room runs
  short these rows give way first, but an agent with a question keeps one line,
  and a lane's second line makes room for it.
- **The speed** at which the world goes by is how much is running.
- **A train or a plane** in the sky means nothing. They pass more often when the
  machine is quiet.
- **Fireworks** are ten passing jobs in a row, and **a blimp** is the day's
  fiftieth job.
- **Night** falls once nothing waits and nothing has run for an hour: a moon, more stars,
  an empty road passing slowly, and one dim line that names the last job, how it
  ended and how long ago. Agents keep their buildings and lights. The next job
  brings the day back.
- **The scenery** is the machine's own, worked out from its name, so two machines
  look different; `tui.visual.accent` in the [config](config.md) changes a color
  when two look alike.

A smaller pane shows less of the race. It gives these up in turn:

1. The train and the plane.
2. The fireworks and the blimp.
3. The billboards, then the crowd.
4. The windows.
5. The names on the buildings.

The cars, the city vehicles, the spire lights, the amber disc and the start of
each key row stay the longest.

### The office

One open floor, seen straight on from a raised angle, with the machine's city in
the windows along the back wall. It shows the same jobs and agents as the race,
by the same rules for colors, names, times and what counts as more than fit.

- **A glass office** is one Claude Code agent's, its name over the door. The
  screen and the tint of the glass say how the agent is doing: green while it
  works, dim green while it waits on background work, soft blue for ten minutes
  once it has finished, then gray as it goes home. The office empties an hour
  after its turn ended.
- **An agent with a question box or a plan approval open** walks out on the
  floor, arms up, under the amber disc with the "cool S" in it, and stays until
  you answer. Where the floor has no room, it stands at its desk and the disc is
  over its office. Amber means this and nothing else.
- **Subagents** walk in and work in their agent's color: an `Explore` one walks
  to the shelves and back, a `Plan` one stands at the whiteboard, a reviewer
  holds a clipboard by its agent's door or goes along with one of its agent's
  jobs, a `general-purpose` one sits at an open desk, and any other type stands
  at one. A lit monitor is a tool call open, and an open book on an agent's desk
  is a skill in use.
- **Jobs** are parcels, each carried by a gray courier, in the color of the agent
  that sent it. Waiting ones stand in a group by the
  water cooler, the next to start nearest the floor. A running job's courier
  crosses the floor to the elevator, as far along as the job is through its
  usual duration, and one past it waits at the doors. One sent to a runner stays
  at the back of the group until it runs there. A number counts those there is
  no room for.
- **The elevator** takes a job that passed, under a green light.
- **A red parcel** is a failed job: its courier drops it, a coworker in a white
  vest runs in, and it then waits on a hand truck at the back of the group until
  that lane starts a job, after at least a minute, or for five minutes. A gray
  parcel is a job that was killed, and its courier walks out.
- **A rope** that keeps the group back is a held queue, and **a striped sign** by the
  elevator a draining one.
- **A janitor with a cart** is a maintenance job (`skram maintain`). **A
  messenger** who leaves a note at an agent's door is your own prompt to that
  agent; Skram reads only when you sent it, never what it said.
- **The wall chart** is today's score as one bar, which grows with each pass and
  drops at a failure. **The wall screen** steps through the last few finished
  jobs, framed green for a pass and red for a failure.
- **The key** is the race's: a row a lane, and a row an agent.
- **The speed** at which people move is how much is running.
- **In the windows**, the train, the plane, the fireworks and the blimp mean what
  they mean in the race, where the windows are tall enough to show them.
- **After hours**, once nothing has run or waited for an hour, the desk lamps go
  off, the city lights up, a guard walks the floor with a flashlight, and one dim line
  names the last job. While the machine is quiet, somebody may come to water the
  plants. The plants and the fish tank mean nothing.
- **The paint** on the walls and the floor is the machine's own, worked out from
  its name; `tui.visual.accent` in the [config](config.md) colors the machine's
  name.

A smaller pane shows less of the office, and people get smaller before anybody is
left out. It gives these up in turn:

1. The plants and the fish tank.
2. The wall chart and the wall screen.
3. The offices' glass and furniture, leaving the desks.
4. The windows.
5. The names.

As a pane narrows, the way in and the elevator leave the back wall for its
sides, the elevator's doors shrink, and then the shelves, the whiteboard and the
water cooler go.

### The harbor

A bay, seen from a raised angle, with the machine's sky and a far town along the
top. It shows the same jobs and agents as the race, by the same rules for colors,
names, times and what counts as more than fit.

- **A lighthouse** on the far shore is one Claude Code agent, painted in its
  own color, its name over it. The lamp, and the path of light it lays down
  the water, say how the agent is doing: green, dim green, soft blue, then gray
  and out, as in the race. The lamp turns while the agent runs a tool itself. An
  open question is the amber disc with the "cool S" over the lighthouse.
- **A window** in a lighthouse is a subagent, and a white gallery a skill in use.
- **Small boats** are the subagents again, each with a flag in its agent's color:
  a sailboat is `Explore`, a raft with a mast `Plan`, a pilot boat a reviewer, a
  fishing boat `general-purpose`, and a speedboat any other type. One is brisk
  while a tool call is open and drifts while it waits.
- **Cargo boats** are jobs, in the color of the agent that sent them. Waiting ones lie at anchor behind the breakwater on the left,
  the next to start nearest the open water. A running one crosses to the quay, as
  far along as the job is through its usual duration, and one past it stands off
  the quay. A job that passed comes in under a green lamp on the crane.
- **A red boat**, listing, is a failed job: a lifeboat runs to it, then a tug holds
  it at the back of the anchorage for as long as the race's tow truck would. A
  gray one was stopped, and drifts out.
- **A line of floats** across the anchorage, with a patrol boat by it, is a held
  queue, and **striped buoys** off the quay a draining one.
- **A dredger** is a maintenance job, and **a rowboat with a mail flag** your own
  prompt to that agent.
- **The containers** on the quay are today's score, one a pass, fewer after a
  failure. **The notice board** steps through the last few finished jobs, framed
  green or red.
- **In the sky**, the train, the plane, the fireworks and the blimp mean what they
  mean in the race.
- **The swell** runs faster the more is running. Gulls and a dolphin come only
  while the machine is quiet, and mean nothing else.
- **At night**, once nothing has run or waited for an hour, the moon is up, a
  watchman rows by with a lantern, and one dim line names the last job.

A smaller pane gives these up in turn: the gulls, the dolphin, the watchman and
what passes in the sky; the containers and the notice board; the far town; the
lighthouses, down to their lamps; the names.

### The space war

Two fleets face each other across your line: yours on the left, the enemy's on
the right. In a tall pane yours is along the bottom and the enemy comes down. It shows the same
jobs and agents as the race, by the same rules for names, times and what counts
as more than fit.

- **The station** is this machine, with its name.
- **A mothership** is one Claude Code agent, in its own color, its name under it.
  Its lamp and running lights say how the agent is doing: green, dim green, then
  soft blue, as in the race, and the whole hull turns gray once it has long
  finished. It burns astern while the agent runs a tool itself. An open question
  is the amber disc with the "cool S" beside it.
- **A lit bay** on a mothership is a subagent, and the white mark at its bow a
  skill in use.
- **Wingmen** are the subagents again, flying in formation with their
  mothership: a scout with a dish is `Explore`, a survey craft `Plan`, a lens
  craft a reviewer, a shuttle `general-purpose`, and a pod any other type. One is
  brisk while a tool call is open and drifts while it waits. A reviewer at work
  keeps by one of its agent's fighters. No wingman fires at a job.
- **Enemy ships** are jobs, one each. Those of one lane wait in a group of their
  own, the next to start nearest your side, and more than fit become a number.
- **A fighter** takes on each running job. It flies from the mothership of the
  agent that sent the job, in its color, or else from the station, in silver.
- **A running job's** enemy advances on your line under that fighter's fire, as
  far as the job is through its usual duration. Past that it presses the line. A job sent to a runner stays at the back of its group until it runs
  there.
- **A burst** with green corners is a pass.
- **An enemy that breaks through** is a failed job: it hits the mothership of the
  agent that sent it, or the station for a job no agent sent, and the hit shows red.
  A white medic shuttle comes, then a tug holds the wreck at the back of its
  lane's group for as long as the race's tow truck would. An agent's job whose
  mothership is not on screen strikes no hull.
- **A gray enemy** that withdraws is a job that was killed.
- **A shield wall** between the fleets, with a patrol cruiser by it, is a held
  queue, while running jobs go on. **Striped beacons** where the enemy arrives
  are a draining one.
- **A salvage ship** is a maintenance job (`skram maintain`), and **a white capsule** flying to a
  mothership your own prompt to that agent.
- **The green marks** are today's score, one a pass, fewer after a failure. **The
  framed board** steps through the last few finished jobs, framed green or red.
- **The key** is the race's: a row a lane, and a row an agent.
- **In the sky**, a comet and a satellite are the race's train and plane, and a
  hauler towing the machine's name is its blimp. Fireworks mean what they mean
  there.
- **The stars** drift faster the more is running. A tumbling rock crosses only
  while the machine is quiet, and means nothing else.
- **A quiet front**, once nothing has run or waited for an hour: the sun is
  eclipsed to a thin crown, a drone patrols, and one dim line names the last job.
- **The haze** behind your side is the machine's own, worked out from its name;
  `tui.visual.accent` in the [config](config.md) changes its color.

A smaller pane gives these up in turn:

1. The rock.
2. What passes in the sky.
3. The green marks and the framed board.
4. The sun.
5. The lit bays and the skill's mark.
6. The names.

### In every theme

`?` on the Visual tab opens its legend: what each mark and color means. A pane
too small for all of it splits it into pages, in order and group by group, jobs
first: `?` turns the page, and closes the legend after the last one. `Esc` or
any other key closes it at once.

`f` shows the picture full screen, with no tab bar and no footer; `f` or `Esc`
brings them back, and `q` quits. The number keys, `Tab` and `Ctrl`+arrows still
switch tabs: the other tabs keep their bar, and coming back to the Visual is full
screen again. To start there, for a pane that only watches:

```bash
skram tui --visual
```

To see the Visual with nothing running, play its demo. It shows a made-up
machine at speed, with a failure, open questions, a held queue and a draining
one, and it repeats. It needs no config, reads no queue or transcript, and
writes nothing. `q` quits.

```bash
skram tui --visual --demo
skram tui --visual --demo --theme office
```

`t` turns themes in the demo too, and the pick is not kept.

The Visual tab of `skram tui` draws its picture in colored characters (half
blocks and braille dots), so it needs a UTF-8 terminal with a font that has
them, and color:

| Terminal has | The Visual shows |
|---|---|
| 24-bit color | the picture as designed |
| 256 colors | the same picture, each color the nearest of the 256; gradients turn into bands |
| fewer, or `NO_COLOR` is set | one line: it needs a 256-color terminal |

Skram reads this from `COLORTERM` (`truecolor` or `24bit` means 24-bit) and
`TERM`, as the rest of the TUI does.

Inside tmux, what you see also depends on the terminal tmux is attached to: tmux
turns 24-bit color into 256 for one it does not know to have it, with its own,
grayer choice of colors. If your terminal has 24-bit color and tmux does not
know, add this to `~/.tmux.conf`, then detach and attach again:

```
set -as terminal-features ',*:RGB'
```

## The dashboard

`skram dashboard` serves the same three files over HTTP: the queue, the
running jobs, and each job's log streamed line by line as it is written.

```bash
skram dashboard                 # start it, print the URL and a QR code
skram dashboard --local         # this machine only: 127.0.0.1, no tunnel, no QR code
skram dashboard --no-qr         # no QR code
skram dashboard --port 9000     # a port other than 8484
skram dashboard status          # is one running, on what URL, since when
skram dashboard stop            # stop it
```

Starting it detaches a child process and returns; the URL, the port, the PID,
and the mode are written to `dashboard-state.json` in the data directory, and
that file is what `status` and `stop` read. The child's own output goes to
`dashboard.log` beside it. One dashboard runs at a time: starting a second
stops the first.

The URL carries a token, and every request needs it, so a link is only as
private as you keep it. `--no-auth` turns that off, which is only sensible on
a network you trust. Without `--local`, Skram opens an
[ngrok](https://ngrok.com) tunnel so the URL works off the machine — that is
the one thing in Skram that talks to a third party, it needs your ngrok
authtoken (`NGROK_AUTHTOKEN`, or ngrok's own config file), and `--local` never
does it. `--local` listens on
`127.0.0.1` and prints a `http://127.0.0.1:<port>` URL, so it opens only in a
browser on the same machine; other machines on your network cannot reach it,
and it prints no QR code.

## The Visual on another screen

`skram tui`'s Visual tab draws this machine at work. `skram visual` serves what
that picture is drawn from as one small JSON document, the Visual document, so
that another screen can draw it too.

```bash
skram visual                 # serve it in the background, on port 8485
skram visual --local         # this machine only: 127.0.0.1, not on the tailnet
skram visual --port 9000     # a port other than 8485
skram visual --at-login      # also start it at each login (macOS)
skram visual status          # whether it runs, where it listens, when it was last asked
skram visual stop            # stop it, and no longer start it at login
```

The document is at `GET /v1/visual`, the only path there is. It holds the
machine's name, its lanes, jobs and agents by name, and a version number in
`schema`. It never holds a command line or your username.

It listens on `127.0.0.1` and, unless you pass `--local`, on this machine's
[Tailscale](https://tailscale.com) IPv4 address. There is no token and no
tunnel: who on your tailnet may reach the port is for the tailnet's policy to
say. It never listens on every interface and never has a public URL. If
Tailscale is down at start, only this machine can reach the document and
`status` says so; the address is looked for again every 15 seconds and served
once it appears. An address that later changes needs `skram visual` again.

The queue, the job records and the agents' transcripts are read only while
somebody has asked for the document in the last 30 seconds. The first request
after a pause reads them before it answers.

Starting it detaches a child process and returns, stopping one already
running. `status` and `stop` read `visual-state.json` in the data directory,
and the child's own output goes to `visual.log` beside it. A change to
`config.yaml` is picked up when you start it again. `skram doctor` has a line
for it: whether it runs, where it listens, when it was last asked, and whether
it starts at login.

### Starting it at login

It does not come back by itself after a reboot unless you ask:

```bash
skram visual --at-login              # with any of --port and --local
```

This installs a launchd agent,
`~/Library/LaunchAgents/com.skramstudios.skram.visual.plist`, and starts the
server through it. launchd then starts it at each login with the same flags,
from the path of the `skram` you ran; if that file moves, run the command again.
It starts at login, not at boot, so a Mac nobody logs in to does not serve it.
While the agent is installed, a plain `skram visual` updates it to the flags you
pass. The agent does not restart a server that dies. `skram visual stop` stops
the server, unloads the agent and removes its file. launchd is part of macOS;
elsewhere `--at-login` says it is not supported and changes nothing.

## The metrics stack

Skram can export its job history as Prometheus metrics and bring up a local
stack to look at them:

```bash
skram metrics up            # start the host exporter, write the scrape targets, docker compose up -d
skram metrics status        # the host exporter's health, then what the compose project has running
skram metrics down          # stop the host exporter and the compose project
skram metrics up --addr :9112   # the host exporter on another port
skram metrics up --exporter-only  # the exporter alone, on a runner another machine's Prometheus scrapes
```

The exporter is a Skram process on this machine, not a container. `metrics up`
starts it detached, records its PID and address in `exporter-state.json` in
the data directory, sends its output to `exporter.log` beside it, and waits
until it answers `/health`; running `up` again replaces it. It reads the logs
directory straight off the disk and serves `/metrics` and `/health` on port
2112 of every interface (`--addr` changes that), so another machine's
Prometheus can reach it.

It reads the job dirs, `queue.json`, and the lease files and serves:

| Metric | Type | Labels | What it counts |
|---|---|---|---|
| `skram_jobs_total` | counter | `status`, `project`, `reason`, `runner` | jobs that ended |
| `skram_job_duration_seconds` | histogram | `project`, `target`, `runner` | how long each job ran |
| `skram_jobs_in_flight` | gauge | | jobs running now |
| `skram_queue_wait_seconds` | histogram | `project`, `lane`, `runner` | enqueue to start, per job once it has ended |
| `skram_lane_busy` | gauge | `lane` | 1 while a job holds the lane, else 0 |
| `skram_queue_pending_items` | gauge | `lane` | items waiting in the lane |
| `skram_lease_held` | gauge | `resource`, `holder_machine`, `inbound` | 1 while a job from `holder_machine` holds the resource's lease on this machine, else 0 |
| `skram_exporter_last_scan_unix` | gauge | | when the exporter last read the disk |
| `skram_exporter_parse_errors_total` | counter | | `events.jsonl` lines that were not JSON |

`runner` is the runner a job was sent to, or `local` for a job that ran on
this machine. The wait is `queued_at` to `started_at` in the job's
`status.json`, counted once when the job has completed, failed, or been
killed, so it survives the queue archiving the item and an attempt that
never started is not counted; a job on two lanes is counted in both. A `lane`
is a resource name, or `<resource>@<runner>` for a job sent to a runner. A
lane stays at 0 once the exporter has seen it,
rather than disappearing when its items leave the queue, so an average over
time is the share of that time it was busy. `skram_lease_held` reads the
lease files without changing them: a lease whose job has died is not
counted, and a holder that has been seen reads 0 once its lease is released,
so `inbound` is `true` for a job sent here from another machine's queue and
`false` for a job of this machine's own.

Some queries over these, with the `machine` label the scrape targets carry:

```promql
# share of the last hour each lane was busy
avg by (machine, lane) (avg_over_time(skram_lane_busy[1h]))
# p90 wait per lane over the last day
histogram_quantile(0.9, sum by (le, machine, lane) (increase(skram_queue_wait_seconds_bucket[1d])))
# jobs per runner over the last day
sum by (runner) (increase(skram_jobs_total[1d]))
# who holds each resource now
skram_lease_held == 1
```

Read this part before you try the rest. **The stack is not in the release
archive.** `skram metrics up` runs `docker compose` against the first
`monitoring/docker-compose.yml` it finds, looking in the data directory
(`~/.local/share/skram/monitoring/docker-compose.yml`), then beside the
binary, then in the directory you are standing in. An archive that carries
only the binary, the licenses, the completions, and the herdr plugin has none
of those, so `up` starts nothing and fails with:

```text
Error: docker-compose.yml not found — ensure monitoring/ directory exists
in skram data dir (…) or current directory
```

`status` and `down` still report and stop the exporter there, then say
there is no monitoring stack on this machine. That is the normal state of a
runner, where `skram metrics up --exporter-only` starts the exporter alone,
with no compose file and no scrape targets.

To use it, write that compose file yourself. Skram runs `docker compose` on it
with two directories passed in: the logs directory as `SKRAM_LOGS_DIR`, so the
services can mount the job records read-only, and the scrape targets directory
as `SKRAM_METRICS_TARGETS_DIR` (`~/.local/share/skram/metrics/targets`).
Before it runs compose, `metrics up` writes `skram.json` there, a Prometheus
[file_sd](https://prometheus.io/docs/guides/file-sd/) list: this machine's
exporter as `host.docker.internal:2112`, then each entry under `runners:` at
port 2112 of its `ssh:` host's address (below), each with a `machine` label
(this machine's host name, or the runner's name). Mount that directory into
Prometheus and point a `file_sd_configs` job at it; on Linux the Prometheus
service needs `extra_hosts: ["host.docker.internal:host-gateway"]` to reach
the host. A runner's address is resolved on this machine, since the container
sees neither your SSH config nor this machine's resolver (a Tailscale or
`.local` name, say): its `ssh:` host goes through `ssh -G`, so an alias in
`~/.ssh/config` becomes the host it names, and that host is looked up here and
written as its IPv4 address (else its first address, else the name itself).
Run `metrics up` again if that address changes. A runner is scraped only when
its own exporter is running, so run `skram metrics up --exporter-only` there
too. If compose fails, `up` stops the exporter again, so the stack is up whole
or not at all. Everything else about the stack is yours to decide. The URLs
`metrics up` prints afterwards assume Grafana on 3333, Prometheus on 9090, and
Loki on 3100, so those are the ports to publish if you want the printed links
to work.

### Project dashboards

A project can bring its own Grafana dashboards. Set `metrics.dashboards` on it
(see [`metrics:`](config.md#metrics)) and `skram metrics up` bind-mounts that
folder read-only into the Grafana service, which shows it as a folder named
after the project. Every dashboard file under the folder, at any depth, appears
in that one Grafana folder. `up` prints one `dashboards <project> <folder>` line
per project it mounted, and a warning on stderr for a declared folder it
cannot mount. It writes the mounts to `compose.override.yml`, and one Grafana
provider per project to `grafana-dashboards/`, in `~/.local/share/skram/metrics/`,
and runs compose with your file and that override; with no project declaring
dashboards there is neither, and compose runs on your file alone.

Your compose file must name the Grafana service `grafana` and mount its
provisioning directory at `/etc/grafana/provisioning`, with a `dashboards`
directory in it: the override mounts the generated providers over that
directory, and each project's folder at
`/etc/grafana/project-dashboards/<project>`.

The contract a project's dashboards and its metric and log pushes rely on:

| What | Value |
|---|---|
| Prometheus remote write | host port 9090, `/api/v1/write` |
| Loki push | host port 3100, `/loki/api/v1/push` |
| Grafana datasource uid for Prometheus | `prometheus` |
| Grafana datasource uid for Loki | `loki` |

Dashboards should query those two uids; Skram knows nothing else about what a
project's dashboards show.

Nothing else in Skram depends on any of this. The job records the stack would
read are the same ones `skram status`, `skram logs`, and `skram explain`
already read straight off the disk.

---

Elsewhere: the docs [index](README.md) lists every page, and the
[README](../README.md) has the install steps and the first loop. Every
configuration key — `resource:` and `ephemeral:` above, and the two
directories — has its entry in the [configuration reference](config.md), and
an item that never starts is the first subject of
[troubleshooting](troubleshooting.md). The same behavior reached by an agent
is on the [agent setup](agent-setup.md) and [MCP](mcp.md) pages.
