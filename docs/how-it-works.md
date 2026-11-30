# How Skram works

Skram has no server and no database. One config file says what your projects
are, one JSON file holds the queue, and each job gets a directory of its own.
Every command reads and writes those files directly, so one queue is shared by
every shell, checkout, and agent on the machine with nothing to start first.

This page covers the behaviour that `--help` cannot tell you: what is on disk,
when the processor runs, how an item that needs two resources is scheduled,
what a hold stops that a drain does not, what an ephemeral target really is,
what `--on-error stop` cancels, where estimates come from, and what `wait`
exits with.

- [A job on disk](#a-job-on-disk)
- [The queue file](#the-queue-file)
- [The processor](#the-processor)
- [Which project a bare `skram run` means](#which-project-a-bare-skram-run-means)
- [Running in another checkout: `-C`](#running-in-another-checkout--c)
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
- [The dashboard](#the-dashboard)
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

## The queue file

The queue is one JSON file and a lock beside it:

```text
~/.local/share/skram/queue/
  queue.json            the queue: the hold, the processor's PID, every item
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
on demand. Archived items stay readable — `skram explain` looks in the history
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
the one that is its checkout. The MCP `discover` tool and the
`skram://projects/<name>` resource always read the configured `path:`.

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
project and target, is read from the machine the job starts on, and is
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
(`-f`, `-C` with its directory, `--env` and `--runner` with their values,
`--force`, `--need-greens`). So the same commit in another worktree, on a
runner, or with its own `--env`, is the same key; a new commit in the
checkout or in an input, or different arguments, is a new one. Unlike an
[estimate](#estimates) key, flags are not sorted: `--grep A --project B` and
`--project A --grep B` test different things. The same arguments in another
order are another key too, which costs at most one extra run, never a wrong
skip.

A job is recorded green when it exits 0 and every tree was clean when it
started: no uncommitted change and no untracked file that is not ignored, in
the checkout or inside any git submodule initialised in it. A
job whose script fails on clean trees is recorded red; a killed or cancelled
job, or one whose runner was lost, is neither. So is a job that failed with an
environment reason (`disk_full`, `docker_down`, `missing_tool`,
`missing_secret`, `setup_failed`, `start_failed`), whether Skram found it before the target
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
refused (after the target it is the target's own
argument). Every other argument stays in the key, so a green of
`test --fast` never counts toward a gate on `test`.

A red right after a green on the same key is a **flake**: it broke a streak,
so the same trees, target, and args both passed and failed. A red after a
red is not another flake: a failure that repeats is a regression, and only
the red that ended the streak counts. A run queued while the key's streak is
broken says so on stderr, a skip report counts the key's flakes (`flakes`),
and `skram explain` on any job of the key lists them (`ledger.flakes`: job id
and when; `ledger.flake` on the red itself).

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
key: [docker-app, build, api, --scope]
estimate: ~2s  (from 2 runs · target; matched [docker-app, build]; local samples; last run 11s ago)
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
behind a hold, and on a timeout `wait` says so, naming who holds the queue and
why. A job you stop with `skram kill` is recorded as killed, with exit code
137, in its `status.json` and its queue item, so `status`, `queue list`,
`explain`, and `wait` all say `killed`, and `wait` and `run -f` exit 137 for
it. A job any other signal ends — the kernel's out-of-memory killer, a `kill`
from another shell — is recorded the same way, with `reason: signal` and the
signal's name (`SIGKILL`) as `reason_detail`, which `skram explain` shows. A
target that exits 137 on its own is a plain failure.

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
reports the first.

The URL carries a token, and every request needs it, so a link is only as
private as you keep it. `--no-auth` turns that off, which is only sensible on
a network you trust. Without `--local`, Skram opens an
[ngrok](https://ngrok.com) tunnel so the URL works off the machine — that is
the one thing in Skram that talks to a third party, it needs
`NGROK_AUTHTOKEN`, and `--local` never does it. `--local` listens on
`127.0.0.1` and prints a `http://127.0.0.1:<port>` URL, so it opens only in a
browser on the same machine; other machines on your network cannot reach it,
and it prints no QR code.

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
only the binary, the licences, the completions, and the herdr plugin has none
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
[troubleshooting](troubleshooting.md). The same behaviour reached by an agent
is on the [agent setup](agent-setup.md) and [MCP](mcp.md) pages.
