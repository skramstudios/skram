# Configuration reference

Skram reads one YAML file. This page lists every key it accepts, the default
it uses when the key is absent, and what changes when you set it.

The file is shared with the rest of the family: Skram reads `projects:`,
`workflows:`, `reaper:`, `preflight:`, `retention:`, `repos:`, `logs_dir:`,
`queue_dir:`, `runners:`, `accept_runner_jobs:`, `agents:`, and `tui:`, and
ignores every other top-level block except the removed ones at the end of this
page. No block is required: a file without `projects:` loads, with nothing to
run.

- [Where the file is](#where-the-file-is)
- [`projects:`](#projects)
- [`workflows:`](#workflows)
- [`reaper:`](#reaper)
- [`preflight:`](#preflight)
- [`retention:`](#retention)
- [`repos:`](#repos)
- [`logs_dir:` and `queue_dir:`](#logs_dir-and-queue_dir)
- [`runners:`](#runners)
- [`accept_runner_jobs:`](#accept_runner_jobs)
- [`agents:`](#agents)
- [`tui:`](#tui)
- [Blocks another product owns](#blocks-another-product-owns)
- [Keys that are now errors](#keys-that-are-now-errors)
- [Checking the file](#checking-the-file)

## Where the file is

`~/.config/skram/config.yaml`, or `$XDG_CONFIG_HOME/skram/config.yaml` when
that variable is set.

```bash
skram init                      # write a starter file at the default path
skram init --detect             # add the checkout you are in as a project
skram --config ./other.yaml status
```

`init --detect` prints the project it would add, then asks `[Y/n]` in a
terminal. Anywhere else it writes only with `--yes`; without one it writes
nothing and exits 1 with "Nothing written" on stderr. `--dry-run` and `--json`
write nothing and exit 0, and answering `n` exits 0.

`--config` works on every command. The queue processor is started with the
absolute path of the file the item was enqueued from, and that path is passed
to the job, so a job always runs against the configuration that queued it.

The file is read fresh on every command. A bad value stops the command before
anything is enqueued, and the message names the project and the key.

`~/` at the start of a value expands to your home directory. This applies to a
project's `path:`, the paths under `repos:`, `logs_dir:`, and `queue_dir:`.
Nothing else is expanded: environment variables and `$HOME` are literal text.

## `projects:`

A project is a configured place to run targets. The key is the project's name,
which is what you type in `skram run <project> <target>` and what appears in
the queue.

```yaml
projects:
  my-app:
    path: ~/dev/my-app
    script: ops.sh
  api:
    path: ~/dev/api
    makefile: Makefile
  web:
    path: ~/dev/web
    taskfile: Taskfile.yml
  infra:
    path: ~/dev/infra
    justfile: justfile
```

### `path:`

Required. The directory targets run in. It must be absolute once `~/` is
expanded; a relative path is refused with `project "my-app" path must be
absolute`. The directory does not have to exist when the file is read — a
missing one is reported by `skram doctor`, not by the loader.

### `script:`, `makefile:`, `taskfile:`, `justfile:`

Exactly one of the four. The value is the file targets come from, relative to
`path:` unless it is absolute. Setting none is an error naming all four;
setting two is `project "my-app" sets both makefile and justfile; pick one`.

Targets are read by parsing that file. Skram never runs the file to list them,
so discovery works in a shell hook and on a machine that does not have `make`,
`task`, or `just` installed. Includes and imports are not followed.

| Key | Targets come from | A target runs as |
| --- | --- | --- |
| `script:` | the arms of a column-0 `case … in` block, one-line (`deploy) ./do-deploy.sh ;;`) or multi-line, quoted or bare, `a\|b)` alternatives each their own target (a flag alternative such as `-h` is ignored, so `help\|--help\|-h)` is `help`); a trailing `# comment` on the arm (after `;;` for a one-line arm) is the help text | `bash <file> <target> [args]` |
| `makefile:` | every name in a `.PHONY:` line and every `target: ## help` rule; with neither, every plain-name rule | `make -f <file> <target> [args]` |
| `taskfile:` | the top-level `tasks:` keys, minus `internal: true`; `desc:` is the help | `task --taskfile <file> <target> [-- args]` |
| `justfile:` | column-0 recipes, minus `[private]` and `_`-prefixed names; the comment run above is the help | `just --justfile <file> <target> [args]` |

Arguments you add after the target are passed through unchanged.

### `resource:`

The shared thing this project's targets must not touch at the same time as
another job: a cluster, a Docker VM, a deploy target. Each resource has one
lane, and a lane runs one job at a time.

```yaml
projects:
  api:
    path: ~/dev/api
    makefile: Makefile
    resource: kind-dev
  web:
    path: ~/dev/web
    taskfile: Taskfile.yml
    resource: [kind-dev, docker]
```

Default: the project's own name, so an unconfigured project takes turns only
with itself. A scalar or a list; a list means the item waits for every one of
those lanes and holds them all while it runs. Two projects that name the same
resource share one lane, which is how you stop two checkouts from building
against the same cluster.

A name must match `^[a-z0-9][a-z0-9._-]*$`, so it can be used as a flag value
and a JSON key. Anything else is refused at load. Names are sorted and
de-duplicated. `check` is taken: it is the lane a
[runner check](runners.md#checking-a-project-there) runs on, so no project may
hold a resource of that name, by `resource:` or by its own name.

### `ephemeral:`

Targets that are read-only and may run immediately: no lane, no item, no job
directory, no history.

```yaml
projects:
  my-app:
    path: ~/dev/my-app
    script: ops.sh
    expose: [build, deploy, status]
    ephemeral: [status]
```

Default: empty — every target is queued. An ephemeral target runs immediately
whether or not `--now` is passed, and `--now` on any other target is an error
that tells you to attach with `-f` instead. The guard also lets an ephemeral
target through when it sees it on a command line.

Keep the list to targets that only read. A target listed here bypasses the
lane, so a write in it can land beside a running job.

### `ledger:`

The project's proof targets: test runs whose green result Skram remembers, so
the same proof is not run twice.

```yaml
projects:
  my-app:
    path: ~/dev/my-app
    script: ops.sh
    ledger: [test, e2e]
```

Default: empty — every target runs every time, and nothing is recorded. A
job of a listed target that exits 0 is recorded green under its key: the git
tree of its checkout and of each [input](#inputs), read when the job starts,
plus the target and its arguments. A later `skram run` of the same key is
not queued: it exits 0 and names the green job and its age. `--force` runs it
anyway, and `--need-greens=N` asks for N consecutive greens. A job whose
checkout or input had uncommitted changes or untracked files when it started
is never recorded. A job may report the trees it actually tested in
`SKRAM_TESTED_TREES`. See [skipping a proof that already
passed](how-it-works.md#skipping-a-proof-that-already-passed-ledger).

List only targets that prove something and change nothing. A deploy, a
build, or a cluster bring-up must run every time it is asked for, so it never
belongs here. An ephemeral target on the list is ignored: it has no job to
record.

### `ledger_trees:`

The paths a ledgered target's key is built from, for a target that reads only
part of its repository.

```yaml
projects:
  my-app:
    path: ~/dev/my-app
    script: ops.sh
    ledger: [web-test, web-lint]
    ledger_trees:
      web-test: [web, package.json]
      web-lint: [web]
```

Default: none — the key uses the git tree of the whole checkout. For a listed
target it uses the hash of each named path at `HEAD` (`git rev-parse
HEAD:<path>`) instead, so a commit that touches only other files leaves the
target skipped. Likewise only an uncommitted or untracked file inside a named
path keeps a green from being recorded, also for a job sent to a
[runner](runners.md). [Inputs](#inputs) count as before, with their whole tree.

Name everything the target reads, lockfiles and shared configuration
included: a change outside these paths will not run it again.

- Paths are directories or files, from the repository's root, and are taken
  literally (no globs). `.` means the whole tree.
- A path that `HEAD` does not hold refuses the run.
- A target that is not in `ledger:`, an empty list, or a path that leaves the
  repository fails the config load.
- A target that reports `SKRAM_TESTED_TREES` reports the hashes of these
  paths; a whole tree's hash never matches them.

### `lane_values:`

Keep what a target produces for its resource, and hand it to every later job
there.

```yaml
projects:
  cluster:
    path: ~/dev/cluster
    script: ops.sh
    resource: kind-dev
    lane_values: kind-dev
```

Default: unset. Nothing is recorded and no job gets `$SKRAM_LANE_ENV`. The
value is one of the project's [resources](#resource). Each non-ephemeral job
of the project on this machine gets `$SKRAM_LANE_ENV`, a file path. A target
that mints something every later job needs, such as an API key an `up`
rotates, writes `KEY=VALUE` lines to it:

```bash
echo "API_KEY=$new_key" >> "$SKRAM_LANE_ENV"
```

When the job ends, whatever its exit code, Skram records each line against
the resource and deletes the file. A later line for the same key replaces
it, `KEY=` with nothing after it removes it, and a job that writes nothing
changes nothing. A key that is not an environment variable name, or one
Skram reserves (`SKRAM_*`, `HERDR_*`, `PATH`, `HOME`), is dropped with a
warning in the job's log.

Every later job on that resource, from any project and any checkout on this
machine, starts with the recorded variables in its environment. A variable
the job's own `env:`, an input, `--env`, or a secret already sets is left as
that says. The values are blanked in the receiving job's log, and `skram
status` lists each resource's value names with the job, target and checkout
that wrote them, never the values (but see `lane_values_shown:` below).
Ephemeral targets neither write nor receive them.

A job sent to a [runner](runners.md) takes part on that runner's own lane
(`kind-dev@mbp2`): its `$SKRAM_LANE_ENV` comes home with the job and is
recorded here, and later jobs sent to the same runner start with those
variables, passed in memory like secrets and never written to the runner's
disk (Skram names them to the job's process in `SKRAM_LANE_NAMES`, and the
shown ones in `SKRAM_LANE_SHOWN`, and removes both before the target runs). The runner must be new enough to take secrets in memory, or the job is
refused before anything is sent. Jobs here and jobs on a runner keep separate
values.

#### `lane_values_shown:`

Say what a resource holds: the keys whose values are safe to print, such as
the image tag a deploy left there.

```yaml
projects:
  cluster:
    path: ~/dev/cluster
    script: ops.sh
    resource: kind-dev
    lane_values: kind-dev
    lane_values_shown: [UI_IMAGE]
```

The producer writes the value as any other, after it succeeds:

```bash
echo "UI_IMAGE=$tag" >> "$SKRAM_LANE_ENV"
```

For a listed key, `skram status` prints the value, `status --json` (and the
MCP `status` tool) adds `value` to its entry, and jobs that receive it keep it
readable in their logs. Beside it are the job that wrote it, its project,
target, actor, runner and time, and `checkouts`: the job's own checkout and
each of its inputs, with the HEAD commit each was on when the job started
(uncommitted changes are not marked). A value written by a Skram from before
this has no `checkouts`.

The list of the project whose job wrote the value counts, as your config
reads now, so another project on the same resource need not repeat it. Do not
list anything secret. `lane_values_shown:` needs `lane_values:`, and a key
that is also the name of one of the project's `secrets:` (or of a run's
`--secret`) is refused. In a job that has a secret with the same value, that
value is still blanked.

### `setup:`

The target that installs what a cold checkout needs, run first in every
checkout Skram set up.

```yaml
projects:
  my-app:
    path: ~/dev/my-app
    makefile: Makefile
    setup: install
```

Default: none. A job sent to a [runner](runners.md), and a local job in a
checkout other than `path:` (a worktree or another clone), runs the setup
target first, as its own step with its own `step_start` and `step_end`
events, then its target. It runs in the same checkout, with the same
environment (`env:`, inputs, and the run's `--env`), inside the job's lane,
lease, and duration. A job in `path:` skips it, so everyday jobs cost what
they cost without it. A job of the setup target itself runs it once, and an
ephemeral target runs none. A workflow job runs a project's setup once,
before that project's first step.

When the setup target exits non-zero the job ends there, with the reason
`setup_failed` and the setup's exit code, and its target never starts;
`skram explain` names the setup target and its output. Skram does not cache
or skip it, so keep the target cheap when nothing changed (a lockfile check
before an install, for one). `skram discover --json` shows it as `setup`.

A name that is not a target in the project's file, or that is listed in
`ephemeral:`, fails the config load, naming the project and the target.

### `runner_check:`

The project's own check of a [runner](runners.md#checking-a-project-there).

```yaml
projects:
  my-app:
    path: ~/dev/my-app
    script: ops.sh
    ephemeral: [preflight]
    runner_check: preflight
```

Default: none. `skram runner check <name> --project my-app` sends this target
to the runner as a job. Naming it is your promise that the target only reads:
it takes no lease and runs beside the project's other jobs. It may also be
listed in `ephemeral:`; the two keys are independent, and in a check the
`setup:` target runs before it either way. A name that is not a target the
project offers (see `expose:`) fails the config load; a project whose file is
not on this machine is left alone.

### `expose:`

The targets this project offers.

Default: empty, which means every target found in the file, in alphabetical
order. When the list is not empty it is a filter and an order: `skram run`,
`skram discover`, the MCP server, the TUI, and the agent tables show only
these, in the order listed, and a name outside the list is not a target you
can run. A name that is not among the file's targets is reported
by `skram doctor`, as is an ephemeral target that a non-empty `expose:` leaves
out (it could never run).

### `env:`

Extra environment variables for every job of this project.

```yaml
projects:
  my-app:
    path: ~/dev/my-app
    script: ops.sh
    env:
      NODE_ENV: production
      DOCKER_BUILDKIT: '1'
```

Default: empty. The values are added on top of the environment the job
inherits, so they win over a variable of the same name. They reach queued
jobs, attached jobs, ephemeral targets, workflow steps, and runs started
through the MCP server. Values are literal: nothing inside them is expanded.
One run can override a value for itself alone with
[`skram run --env NAME=VALUE`](how-it-works.md#per-job-variables---env),
which is set after `env:` and wins.

### `secrets:`

Secrets a project's jobs receive by name, never by value.

```yaml
projects:
  my-app:
    path: ~/dev/my-app
    script: ops.sh
    secrets: [my-app/STRIPE_TEST_KEY, my-app/TS_OAUTH_CLIENT_SECRET]
```

Default: empty. Each entry is `<namespace>/<NAME>`: a lowercase namespace
(`[a-z0-9][a-z0-9-]*`) and a `NAME` that is an environment variable name. Just
before a job's `setup:` and target start, Skram runs `skram-vault secret env
<names> --json` on the machine that queues the job (found on Skram's own
`PATH`, not the job's; Skram never reads the secret store itself) and exports
each value to the setup and the target under its bare `NAME`, after `env:` and
the inputs. A job sent to a runner is resolved here too, and each step of a
workflow gets its project's secrets.
`skram run --secret NAMESPACE/NAME` adds names for one run, and the MCP `run`
tool takes `secrets`; both join the project's list. An ephemeral target runs
without a job, so it runs without secrets (the project's `secrets:` are not
given to it) and `--secret` on one is refused.

Skram keeps the name and never the value: the queue item and `status.json`
carry names only, the stored command carries neither, and every resolved value
is blanked from the job's output wherever Skram writes it (`raw.log`, events,
the terminal, `status`, `explain`, the ledger), each exact occurrence becoming
`‹secret:NAME›`. Blanking works line by line, and a value shorter than 8
characters is blanked only where it stands as a whole word. A multi-line value
(a PEM key) is blanked whole and line by line, except its `-----BEGIN …-----`
and `-----END …-----` lines. A value that a
target transforms (base64, a prefix cut off) is not recognized.

A name that is not `<namespace>/<NAME>`, two names with one `NAME`, and a
`NAME` that is also a key of the project's `env:`, one of its
[inputs](#inputs), or the run's `--env`, or a variable Skram sets itself
(`PATH`, `HOME`, `SKRAM_*`, `HERDR_*`), are refused, naming both, when the
config loads or the run is made. If a name does not resolve or resolves to an
empty value, or `skram-vault` is missing from Skram's `PATH`, too old to have
`secret env`, or silent for two minutes, the job fails at
once with reason `missing_secret`: the detail names the secret, the machine,
and what `skram-vault` said (its `next` line is the fix), and neither the
setup nor the target starts. Like the other environment reasons it records
nothing on a [ledgered](#ledger) target. A job sent to a runner gets its
secrets too: see [Secrets on a runner](runners.md#secrets-on-a-runner).

### `inputs:`

The other repos this project's targets read, one environment variable each.
A project whose script builds from one repo and tests from another names both
here instead of pinning their directories as literals in `env:`.

```yaml
projects:
  my-app:
    path: ~/dev/my-app
    script: ops.sh
    inputs:
      LIB_DIR: my-lib
      E2E_DIR: my-e2e
repos:
  my-lib:
    remote: my-org/my-lib
    paths: [~/dev/my-lib, ~/work/my-lib]
  my-e2e:
    paths: [~/dev/my-e2e]
```

Default: empty. The key is the variable, the value the name of an entry under
[`repos:`](#repos). An input is always the repo's root; a subdirectory is the
script's business. Each input has a default directory: the first of the repo's
`paths:` (after `~/` and glob expansion) that exists as a directory on this
machine, so one file works on two machines that keep their checkouts in
different places.

The loader refuses, naming the project and the variable:

- a repo that is not under `repos:`, or one with no `paths:`;
- a variable that `env:` also sets, since the file would have two answers
  for it;
- a variable that is not an environment name (`^[A-Za-z_][A-Za-z0-9_]*$`).

A repo none of whose paths exists here is not a load error, since another
machine may have it: `skram doctor` reports it, one line per project.
`skram discover` lists each input under its project with the default
directory; `skram discover --json` carries them as `inputs`, keyed by
variable, each with `repo`, `default`, and `error` when there is no default.

A job follows each input the way it follows the project's own checkout: to the
checkout of that repo you stand in, to one you name with `-C <dir>`
(repeatable, one per repo, and it beats the directory you stand in), and
otherwise to the default. So from a worktree of `my-lib`, `skram run my-app
build` builds that worktree, and `skram run my-app test -C ../my-lib--x -C
../my-e2e--x` binds both inputs from anywhere. See [running in another
checkout](how-it-works.md#running-in-another-checkout--c).

`skram discover` follows inputs the same way: run from a checkout of one, or
with `-C`, it prints the same `input VAR → dir (default …)` line `run`
prints for each input that resolves off its default, and `skram discover
--json` adds `dir` (absolute) to that input's object. Nothing extra when
every input is on its default. The `### Targets: <project>` table
`install-rules` writes, and the matching `skram://projects/<name>` MCP
resource, carry one more line for a project with inputs — `` Inputs:
`LIB_DIR` (repo `my-lib`), `E2E_DIR` (repo `my-e2e`). `` — naming each
variable and repo, never a machine path, so the table is still a function
of your config alone.

The target sees each variable set to the directory it resolved to, and
`SKRAM_INPUT_<VAR>_DEFAULT` (for example `SKRAM_INPUT_LIB_DIR_DEFAULT`) set to
the default directory, so a script can fall back to the default checkout for
files a worktree does not have. Both are set after `env:` and the environment
the job inherits, so they win. This holds for queued, attached (`-f`), and
ephemeral runs. `skram run --env` refuses an input's variable: `-C` is the
only way to move an input.

A run is refused, before anything is queued, when an input has no default
and nothing named a checkout of its repo. `skram run` prints one line on
stderr for each input that is off its default,
`input LIB_DIR → /home/me/dev/my-lib--x (default /home/me/dev/my-lib)`, and
nothing when every input is on its default. Inputs never create a lane or
change a target's estimate history.

Every job records where its inputs resolved. The queue item, the job's
`status.json`, its `job_start` and `job_end` events, and every `--json`
report that names the job or item (`run`, `status`, `queue list`, `wait`,
`explain`, `logs`) carry `inputs`, keyed by variable, each with `repo`,
`dir` (the absolute checkout the job read), `default` (the repo's
default directory, absent when it has none on this machine), `head` (the
commit `dir` was on when the job was queued), and `head_at_start` (the
commit it was on when the job started; absent until then). An input on its
default has `dir` equal to `default`. The key is absent for a project with
no inputs:

```json
"inputs": {
  "E2E_DIR": { "repo": "my-e2e", "dir": "/home/me/dev/my-e2e", "default": "/home/me/dev/my-e2e",
               "head": "3f9c…", "head_at_start": "3f9c…" },
  "LIB_DIR": { "repo": "my-lib", "dir": "/home/me/dev/my-lib--x", "default": "/home/me/dev/my-lib",
               "head": "a1b2…", "head_at_start": "c3d4…" }
}
```

Where each input resolved is fixed when the job is queued: editing `paths:`
while it waits does not move it. What is in that directory is read when the
job starts, so a commit or checkout in an input's directory while the job
waits changes what it builds. When `head_at_start` differs from `head` the job
still runs, and its log gets one warning line per moved input, also written as
a `warn` event tagged `input_drift`:

```text
[skram] WARNING: input LIB_DIR HEAD moved between enqueue and start: a1b2… → c3d4… (/home/me/dev/my-lib--x); the job runs what is there now
```

`explain` shows the move on that input's line under `Inputs:`, lists the
moved variables as `inputs_drifted` in `--json`, and after a failure adds a
hint naming the commit the job actually ran. This covers an input on its
default too: the configured checkout switching branch under a pending job
is visible the same way. An input whose directory is gone (or is no longer
a git checkout) when the job's turn comes fails the job without running,
with the reason `checkout_removed` and a detail naming the variable and the
directory; `explain` suggests re-running with `-C` naming another checkout
of that repo, or its default.

Human output names each input that is off its default by its directory
name, after the project's own checkout when that is off `path:` too, in
variable order: `my-app/build (my-lib--x)`, or
`my-app/build (my-app--feature, my-lib--x)`. When every input is on its
default the label is the same as for a project without inputs. `status`,
`queue list`, `logs -F`, `explain`, `skram tui`, the dashboard, and the
[herdr](herdr.md) sidebar all use this label; `explain` also lists every
input with its directory and default under `Inputs:`.


### `target_inputs:`

By default every target of a project reads every input. A project can say
which a target reads:

```yaml
projects:
  my-app:
    inputs: {LIB_DIR: my-lib, E2E_DIR: my-e2e}
    target_inputs:
      test: [E2E_DIR]     # test reads one input
      lint: []            # lint reads none
```

A target listed here reads only those inputs: its job resolves, records,
reports, keys its ledger on, and checks drift and `checkout_removed` for those
alone. A target not listed reads every input, exactly as before.

- The other inputs are still exported to the child at their default checkout
  (`VAR` and `SKRAM_INPUT_<VAR>_DEFAULT`), so a script that names one keeps
  working. One with no checkout on this machine is not exported, and
  does not stop the run.
- Standing in a checkout of an input the target does not read binds nothing.
  `-C` naming one is refused, naming the inputs the target reads.
- On a runner, only the inputs the target reads are sent, and only those
  variables are set there; the others' repos never reach the runner.
- A workflow step scopes by its own target; the workflow's record is the union
  of what its steps read.
- The loader refuses a name that is not one of the project's inputs, or one
  listed twice. A key that names no target of the project scopes nothing (the
  target does not exist); `skram doctor` warns about it, and `skram discover`
  prints it as a note.
- `skram discover --json` gives each listed target an `inputs` list (`[]` for
  none); an unlisted target has no `inputs` key. `skram discover` prints
  `[reads LIB_DIR]` beside it.
- `--env` is still refused for every input's variable, read or not.

### `runner:`

```yaml
projects:
  api:
    path: ~/src/api
    makefile: Makefile
    runner: build-box
```

The [runner](runners.md#a-projects-default-runner) this project's jobs go to
when a run names none: a key of the top-level [`runners:`](#runners) block.
Empty (the default) runs jobs on this machine, and `--runner local` runs one
here whatever the project says. A name that is not in `runners:` is a config
error. An ephemeral target always runs here, except as the project's
[`runner_check:`](#runner_check).

### `tools:`

```yaml
projects:
  api:
    path: ~/src/api
    makefile: Makefile
    tools: [docker, pnpm]
```

The commands this project's targets need, as bare command names (`pnpm`, not
a path); a path or a shell word is a config error naming the project and the
entry. Empty by default. Unlike a runner's own [`tools:`](#runners), which
only warns, these are a requirement. Naming `docker` is also what arms the
Docker engine check before each job and the one start of a stopped Docker
Desktop or OrbStack; a project that runs Docker without naming it gets neither.

Before a job of the project starts, Skram looks each one up on the `PATH` the
job will have, on the machine it starts on: this machine's (the queue's own
`PATH`, or the one the project's `env:` or a run's `--env` sets), or a
runner's login-shell `PATH`, asked in the same hello that checks the runner
before anything is sent. A missing tool fails the job at once with reason
`missing_tool`, the detail naming the tool and the machine; on a runner
nothing has been sent yet. It is an ordinary failed job, with a job
directory, events, exit code 1, and its `--on-error` applies. An ephemeral
target runs as always, unchecked.

Naming `docker` also turns on the [Docker engine checks](#the-docker-engine):
the engine must answer and have room before the job starts. `skram discover
--json` lists the names as the project's `tools`, and `skram runner check`
looks for them on the runner the project defaults to.

These checks apply to a `skram run <project> <target>` job. A
[workflow](#workflows) job is checked against the host disk floor, and against
the Docker engine only when a step's project names `docker` and sets an engine
floor [of its own](#a-projects-own-floors). Its steps' projects' `tools:` are
not looked up.

### `artifacts:` and `artifacts_limit:`

```yaml
projects:
  web:
    path: ~/src/web
    script: ops.sh
    artifacts: [test-results, playwright-report, 'logs/*.log']
    artifacts_limit: 200MB
```

Files a job makes that you want to keep: test traces, reports, logs. When a
job ends, whatever its status, the files these globs match and the job wrote
are packed into one archive, `artifacts.tar.gz`, at the top of its [job
directory](how-it-works.md#a-job-on-disk), each at its path relative to the
project's directory. A job stopped by `skram kill` or another signal is
packed too.

Each entry is a glob relative to the project's directory in the checkout the
job ran in: the directory its script or Makefile runs in (`*`, `?`, and `[…]`,
one path segment each). A match that is a directory brings every file under
it. Symlinks are never followed, and a match that resolves outside that
directory is left out. A file last modified before the job started is left
out too: a report an earlier job left in the checkout is that job's, not this
one's. Member names in the archive are relative to it too. No match writes no
archive.

`artifacts_limit` caps the archive (default `500MB`; units `KB`, `MB`, `GB`,
`TB` are binary, so `1MB` is 1048576 bytes, and a bare number is bytes).
When the matches are more than that, the files are taken in this order:

1. Glob by glob, as `artifacts:` lists them. Put what you need most first
   (`[test-results, playwright-report]` keeps the traces ahead of the report).
   A file two globs match belongs to the first.
2. Within a glob, the newest first by modification time, then by path.

A file that would pass the limit is left out and the next one is tried, so one
huge file does not take the smaller ones after it with it. One warning in the
job's log says how much matched against the limit, how many files and bytes
were left out, and names the first ten. A job sent to a [runner](runners.md) is packed there
and its archive comes home with the rest of the job directory.

`wait --json` and `explain --json` name the archive as `artifacts`, `status
--json` names the most recent job's as `most_recent_artifacts`, and `explain`
prints it on an `Artifacts:` line; each leaves it out when there is none.
`skram prune` removes it with its job directory.

`artifacts:` applies to a `skram run <project> <target>` job. A
[workflow](#workflows) job does not pack its steps' projects' artifacts.

### `metrics:`

```yaml
projects:
  web:
    path: ~/src/web
    script: ops.sh
    metrics:
      dashboards: monitoring/dashboards   # relative to path:
```

`metrics.dashboards` names a folder of Grafana dashboard JSON files in the
project's checkout, relative to `path:`. `skram metrics up` mounts it
read-only into the host Grafana, which shows it as a folder named after the
project (`web` above). Every dashboard file under it, at any depth, appears in
that one Grafana folder; subfolders do not become folders of their own. Grafana
reads the files straight from the checkout, so an edit shows up within about 30
seconds without running `up` again; adding or removing the key takes another
`metrics up`. The folder always comes from `path:`, never from a worktree or
`-C` checkout. An absolute path, one that leaves `path:`, a project name with a
`/`, or two projects naming the same folder is a config error. A folder that is
not there, is a file, or is a symlink out of `path:` is a warning on stderr and
is skipped; `up` still succeeds. It is the only key under `metrics:`. See [The metrics
stack](how-it-works.md#project-dashboards).

### `e2e:`

```yaml
projects:
  my-app:
    path: ~/dev/my-app
    script: ops.sh
    e2e:
      scopes: [smoke, checkout]
      iterate: skram run my-app test -- --scope=<s> "--grep=<title>"
      fast: --fast
      deploy: skram run my-app rebuild-and-deploy <svc>
      gate: skram run my-app cluster-run -- --scope=<s>
      dev: pnpm dev against the running cluster
      runners: --runner build-box when this machine is busy
```

The end-to-end recipe for this project, written once on this machine so an
agent does not have to guess it. Every key is optional and free text;
`scopes:` is a list, the rest are one line each: `iterate` (a warm run of one
test on the running cluster), `fast` (the flag that shortens timeouts and stops
at the first failure), `deploy` (rebuild and redeploy one service), `gate`
(the cold, full run), `dev` (a dev server against the cluster), and `runners`
(when to use another machine). Skram checks the shape only and never runs
these. `skram agent install-rules` renders the stanza as an `### E2E recipe`
table inside the project's section of `AGENTS.local.md`, after its targets
table. When a project has a target named `test`, `tests`, `e2e`, or with one of
those as a `-`, `_` or `:` separated word (`cluster-test`), or `cluster-run`,
and no `e2e:` stanza, `install-rules` prints a `SKIP` line saying so. The
line is advisory: it goes by target names alone, so a plain unit `test`
target draws it too. Ignore it for a project with no end-to-end suite;
nothing else changes.

### `guard:`

The guard is a shell hook. It reads a command an agent is about to run and
blocks the ones that would bypass the queue: a project's ops script anywhere
(unless the target is ephemeral), a `make`, `task`, or `just` target of a
project that applies where the command runs and is backed by that file, and
`kubectl` mutations, `docker build`, `compose up`/`down`, and Docker
clean-up (`prune`, `rmi`; use `skram maintain`) anywhere. A command sent over
`ssh` is judged too: the same `kubectl` and `docker` rules, and any `make`,
`task`, or `just` call that runs something
([agent setup](agent-setup.md#3-install-the-guard)). It fails open: anything it
cannot judge is allowed.

```yaml
projects:
  my-app:
    path: ~/dev/my-app
    script: ops.sh
    guard:
      enabled: true
      allow:
        - '^kubectl get '
        - '^docker compose ps'
```

`allow:` is a list of RE2 regular expressions. Default: empty. Each pattern is
matched against the single command and against the whole command line, so a
pattern can exempt one command in a chain. The allow list of a project applies
where that project applies: inside a checkout the `repos:` block ties it to,
or one that contains the project's `path:`. It exempts the `kubectl`, `docker`,
and `make`/`task`/`just` rules; a configured ops script is blocked regardless.

`enabled:` defaults to true. `false` takes the project out of the guard: its
ops script, its `make`/`task`/`just` targets, and its `allow:` list are all
ignored. The `kubectl` and `docker` rules belong to no project and still
apply; use `allow:` on a project that applies there for a command you want
through. One `SKRAM_*` variable turns the guard off in a shell, and
[troubleshooting](troubleshooting.md) lists it; registering the hook is on the
[agent setup](agent-setup.md) page.

### Keys Skram loads and does not act on

Two project keys are parsed, validated as YAML, and then left alone by every
`skram` command. They are read by programs that embed Skram's queue and
register verbs of their own. Set them only if something you run asks for them.

```yaml
projects:
  my-app:
    path: ~/dev/my-app
    script: ops.sh
    commands:
      deploy:
        args: [deploy, --wait]
      full-setup:
        steps:
          - label: create the cluster
            args: [cluster-create]
            flag: with-cluster
            optional: false
      release:
        workflow: deploy-stack
    service_routes:
      web: my-app
```

- `commands:` — named argument lists for an embedder's own verb. An entry
  takes `args:`, the arguments handed to the project's file; or `steps:`, a
  list run in order, each with its own `args:`, an optional `label:` for the
  log, `optional:` to let a failure pass, and `flag:` naming a switch that
  must be on for the step to run; or `workflow:`, naming an entry of the
  `workflows:` block.
- `service_routes:` — a map an embedder can use to route a name to a project.
  Nothing in Skram reads it.

## `workflows:`

A workflow is several targets with a dependency graph between them.

```yaml
workflows:
  deploy-stack:
    steps:
      - project: infra
        target: cluster-create
      - project: api
        target: deploy
        depends_on: [0]
        args: [--wait]
      - project: web
        target: deploy
        depends_on: [0]
        optional: true
        flag: with-web
```

```bash
skram workflow list                          # the workflows this file defines
skram workflow run deploy-stack              # run one
```

Default: no workflows. Each step takes:

| Key | Default | What it does |
| --- | --- | --- |
| `project:` | required | the project the step runs in; it must exist |
| `target:` | required | the target to run |
| `args:` | empty | extra arguments after the target; `{name}` is replaced by the value of a matching `--var name=value` |
| `depends_on:` | empty | indices of steps that must finish first, counting from `0` in the order written |
| `optional:` | `false` | a failure is logged and the workflow continues |
| `flag:` | empty | the step runs only when `--flag <name>` is passed; otherwise it is skipped and its dependants still run |

Steps with no unmet dependency run in parallel. An index outside the list, a
step that depends on itself, a cycle, an empty step list, and a step naming an
unknown project are all refused before anything runs.

`skram workflow run` queues the workflow as one job. The item names every
lane its steps' projects declare (`resource:`, or the project's own name), so
it starts when all of those lanes are free and holds all of them until its
last step ends; no queued job runs beside a step on a resource the step's
project protects. Inside the job, steps run in parallel where the graph
allows. The item carries the actor, obeys a hold, and takes `-f`, `--json`,
and `--on-error` like `skram run`:

```bash
skram workflow run deploy-stack -f            # attach; the exit code is the workflow's
skram workflow run deploy-stack --json        # the enqueue report, with its lanes
skram wait --last                             # or wait on the item id
skram workflow run deploy-stack -C ../api--feature   # api's steps in that worktree
skram workflow run deploy-stack -C ../lib--x -C ../e2e--x   # each step's inputs follow
```

Run from inside another checkout of a step's repo (a worktree, a second
clone), the steps whose project is in that repo run there, from that
checkout's own backend file, and every other step runs in its `path:`;
`-C, --checkout <dir>` names the checkout explicitly. The item and
`status.json` then carry `checkout`, and the workflow shows as
`_workflow/<name> (<checkout dir name>)`; when steps of two repos each run in
a checkout of their own, `checkout` names the first step's.

Steps follow [inputs](#inputs) the same way. `-C` may be given more than once,
one directory per repo, and each step resolves its own project's checkout and
inputs from that one list and the directory you stand in, exactly as
`skram run` does for that project: a `-C` of a repo the step's project
neither lives in nor reads is ignored for that step, and a step whose project
has no inputs is untouched. Each step's child gets its own input variables
and `SKRAM_INPUT_<VAR>_DEFAULT`, as a `skram run` child does. A `-C` that no
step's repo or inputs can use is refused, naming the steps' projects and
their input repos. The item and `status.json` carry `inputs`, the union of
every step's; two steps whose projects bind one variable to different
checkouts (the same variable name on two different repos) are refused at
enqueue, since the record has one answer per variable: rename the input in
one of the projects.

The job's directory under `logs_dir:` has an event per step, its
`status.json` names the workflow as `_workflow/<name>`, and its exit code is
the first failing step's.

## `reaper:`

Repeated image builds fill the Docker disk. The reaper cleans the machine's
whole Docker engine: it removes every image no container uses once it is old
enough, whatever its tag, then prunes the build cache of every running builder by age and down to a cap. Then it removes
the anonymous volumes no container uses and the unused images inside running
KinD nodes. It touches the Docker engine on this machine only, and never a
named volume, a running container, or a remote registry.

```yaml
reaper:
  enabled: true
  unused_after: 24h
  keep:
    - 'localhost:6001/*:release-*'
  cache_budget: 20GB
  volumes: anonymous
  kind: prune
  after_targets:
    - 'my-app/build*'
  timeout: 5m
  registry:
    keep: 3
    skip_while: [Runner.Worker]
```

| Key | Default | What it does |
| --- | --- | --- |
| `enabled:` | `false` | turns on the automatic reaps: after a job matching `after_targets:`, of a project's [`disposable_images:`](#disposable-images) after its successful jobs, and once before a job fails its [preflight](#preflight) on disk. It does not gate the command: `skram reap` runs either way |
| `unused_after:` | `24h` | an image that no container uses, running or stopped, and that has been here longer than this, is removed, whatever its tag (a branch or lane tag, a timestamp, `latest`). A duration such as `12h` or `72h`, above zero. Age counts from when the image was built, pulled, or last tagged here, whichever is later, so a reproducible build stamped 1970 is as young as the day it arrived. An image exactly this old stays: it must be strictly older |
| `keep:` | empty | `repository:tag` glob patterns (for example `localhost:6001/*:release-*`) that are never removed. `*` never crosses a `/`. An image with several tags is kept when any one of them matches |
| `cache_budget:` | `20GB` | the cap on each running builder's build cache. Each builder is first pruned of cache unused for longer than `unused_after:`, then down to this size |
| `volumes:` | `anonymous` | `anonymous` removes volumes that no container, running or stopped, uses and that Docker created without a name; named volumes are never removed. The step is skipped, with a log line, on a Docker older than 23.0 (or one whose version cannot be read), whose volume prune also removes named volumes. `off` skips the step. `--dry-run` lists the candidates |
| `kind:` | `prune` | `prune` runs `crictl rmi --prune` inside each running KinD node (a container of the `kindest/node` image), removing the images no pod there uses; a node whose prune fails is logged and the rest go on. `off` skips the step. `--dry-run` only counts each node's images |
| `after_targets:` | empty | `project/target` glob patterns. After a job whose project and target match one, and only when it succeeded, a reap runs inside that job. A project's [`disposable_images:`](#disposable-images) are removed after a successful job whether or not it matches |
| `registry:` | `keep: 3`, `skip_while: [Runner.Worker]` | retention for a registry container running on this machine, below |
| `timeout:` | `5m` | the budget an automatic reap runs its whole pass under, and the per-call cap on every destructive docker call it makes (`rmi` and the builder/buildx prunes — a big removal or a cache prune down to budget can legitimately take a while). A read-only call (`image ls`, `ps`, `inspect`, `buildx inspect`, `system df`) is capped at a shorter, fixed 30s instead, so a wedged Docker daemon is killed rather than left to hang the job's lane. A `system df` past its cap only skips the disk usage report. On any other expiry the reap logs which step timed out and stops there, and the job's own exit code is unchanged |

The older keys `image_repos:`, `tag_pattern:`, `tag_patterns:` and
`keep_tags:` are gone, and a config that still has one fails to load with a
message naming `unused_after:` and `keep:`. Images are no longer chosen by
repository or tag shape, because tags carry lanes and branches: age and use
decide, and `keep:` protects what you want to stay. `builders:` is gone too:
every running buildx builder, the default one included, is pruned, so a config
that still lists `builders:` fails to load.

A registry is local when a running container from a `registry` image
(`registry:2`, `registry:3`) publishes a port on this machine. `skram maintain`
asks each local registry for its repositories and tags over its HTTP API, keeps
the newest `registry.keep:` digests per repository (a digest's age is when its
image was built; tags naming one digest share a slot), deletes the rest by
digest, then runs the registry's own `garbage-collect` inside the container. It
never passes `--delete-untagged`, which would also drop the child manifests of
multi-arch images. While a process named in `registry.skip_while:` (an exact
process name, checked with `pgrep -x`) is running, the whole registry step is
skipped with one log line, so a push in flight never loses layers; `[]` never
skips. A registry that does not have deletes enabled is skipped before any
request to it: the reap logs `deletes are not enabled` once, and
[`skram doctor`](#reaper) names it; set `REGISTRY_STORAGE_DELETE_ENABLED=true`
on the container and recreate it. Any other registry (a cloud registry, or one on another machine)
is remote: the reap never calls it, whatever host an image's name carries, and
only the local copies of its images are reaped as images. The reap that runs
after a job does not touch registries, and neither does a manual `skram reap`
(it runs outside the queue; its log says so): `skram maintain`, which holds
every Docker lane, does.

```bash
skram reap --dry-run            # list every image that would be removed, with its age
skram reap --image 'e2e/*:*'    # also remove these now, whatever their age
```

### Disposable images

Some images are never worth keeping once a job is done, such as the ones an
end-to-end run builds. List them under the project:

```yaml
projects:
  my-app:
    disposable_images: ['e2e/*:*']
```

Each entry is a `repository:tag` glob, the syntax of `keep:` above. When a job
of that project succeeds, the matching images are removed on the machine that
ran it, whatever their age, inside the job and before it ends. That happens
even when no `after_targets:` entry names the target; then only these images
go, and the rest of the engine is left to the usual reap. When one does name
it, a single pass does both. A failed, killed or cancelled job removes nothing.
An image a container uses stays, and so does one `keep:` matches. A job sent
to a [runner](runners.md) removes them there, and the runner's own `keep:`
wins. None of this happens unless this block has `enabled: true`, which is
off by default, and `SKRAM_REAP_DISABLE=1` turns it off too.
`skram reap --image <glob>` (repeatable, also `--runner`) removes matching
images the same way now, along with the usual reap; the log marks each image
removed as `disposable`, `--image` or `aged`. `--dry-run` lists them.

The reap logs which image store the engine uses (`image store: containerd` or
`classic`), then each image it removes and, for the images step, how many
images and tags went and how much disk that freed. An image a container uses
cannot go; if a removal is refused anyway it is logged and skipped.
An automatic reap writes the same lines into the job's log and never fails
the job. A structural problem — a Docker daemon that cannot be reached, or a
list of images or containers that cannot be read — fails the command, and is a
log line when the reap runs after a job. One `SKRAM_*` variable skips
automatic reaps without editing the file; [troubleshooting](troubleshooting.md)
lists it.

The cache step runs after the images step, and logs per builder what it pruned
and the step's total freed, read from `docker system df` once its figure stops
falling. When the Docker engine keeps images in the containerd image store,
build cache is held by the images built from it and is freed only once they are
gone, so a prune that ran first would free nothing; the order is the fix.

A builder that belongs to a Docker context other than the current one, as
`default` does on Docker Desktop, is pruned through `docker --context=<name>`.
When that context points at another machine's engine (anything but a local
socket), the builder is left alone and the log says so. The closing line counts
only the builders whose prune succeeded and names any that failed.

On a [runner](runners.md), this section decides only whether a sent job reaps
afterwards (`enabled:` and `after_targets:`). How a runner reaps, for that
reap, for `skram reap --runner <name>`, and for `skram maintain --runner
<name>`, is the `reaper:` section in the runner's own config; see
[Reaping a runner's Docker](runners.md#reaping-a-runners-docker).

A docker call that hangs past its cap is killed either way — the 30s query
cap or, for a removal or a prune, `timeout:`. Run by hand, `skram reap`
reports that expiry as an error and exits non-zero; inside a job it is the
same "structural problem" case above, so it stops the reap and the automatic
pass logs one line naming the step, without failing the job.

## `preflight:`

Before a job starts, Skram checks the machine it will start on. A disk that
is about to fill fails the job at once, instead of partway through as
something that looks like a test failure.

```yaml
preflight:
  min_free_disk: 5GB
  docker_min_free: 10GB
  reap_below: 25GB
  docker_reap_below: 30GB
  start_docker: true
  docker_start_timeout: 2m
```

| Key | Default | What it does |
| --- | --- | --- |
| `min_free_disk:` | `5GB` | the least free space allowed on the volume holding Skram's data directory (`~/.local/share/skram`, or under `$XDG_DATA_HOME`). Written like `cache_budget:`: `5GB`, `512MB`, `1.5TB`, or a bare number of bytes; units are binary (1GB is 1024³ bytes). `0` turns the check off |
| `docker_min_free:` | `10GB` | for a project whose [`tools:`](#tools) names `docker`: the least free space allowed inside the Docker engine's own storage, written like `min_free_disk:`. `0` turns this floor off; the engine must still answer |
| `reap_below:` | `25GB` | the soft floor above `min_free_disk:`: a job on this machine that finds less free space than this on that volume first waits for a maintenance job (see [A soft floor](#a-soft-floor)). Written like `min_free_disk:`. `0` turns it off; a value below `min_free_disk:` is refused when the config loads |
| `docker_reap_below:` | `30GB` | the same soft floor inside the Docker engine's storage, for a project whose `tools:` names `docker`; must not be below `docker_min_free:`. `0` turns it off |
| `start_docker:` | `true` | for a project whose `tools:` names `docker`: when the engine does not answer, start it once before failing the job (see [Starting a stopped engine](#starting-a-stopped-engine)). `false` turns that off |
| `docker_start_timeout:` | `2m` | how long that start and the wait for the engine to answer may take together, a duration such as `90s` or `3m` |

The check is on with no `preflight:` block at all. It runs for every job
except an [ephemeral target](#ephemeral), on the machine the job starts on:

- **A job on this machine** is checked by the queue processor just before
  its target would start.
- **A job sent to a [runner](runners.md)** is checked through the runner's
  answer to the first call Skram makes before sending anything, against this
  machine's `min_free_disk:`. A short disk fails the job there, before any
  commit is pushed. A runner whose Skram is older does not report its free
  space; that is "not measured", and the job is sent as before. The block
  is sent to the runner with the job.

Below the floor, the job fails with reason `disk_full`. It is an ordinary
failed job: it has a job directory and events ending in `job_end`, `skram
wait` exits `1`, and `--on-error stop` cancels the rest of its lane. Its
`reason_detail` names the machine, the free space measured and the floor,
for example `this machine (studio) has 3.2GB free on the volume holding
/home/you/.local/share/skram, below preflight.min_free_disk 5GB`. The job
never waits for space to come back: free some (see
[Running out of disk](troubleshooting.md#running-out-of-disk)) and run it
again.

### A project's own floors

One figure does not fit every build. A project whose targets need more room
raises the floors for itself:

```yaml
projects:
  apps:
    path: ~/dev/apps
    script: ops.sh
    tools: [docker]
    preflight:
      docker_min_free: 45GB
      docker_reap_below: 55GB
      targets: ['cluster-*', full-setup, gate]
```

`projects.<p>.preflight` takes `min_free_disk:`, `reap_below:`,
`docker_min_free:` and `docker_reap_below:`, written as above, and an optional
`targets:`, a list of globs naming the targets they apply to. With no
`targets:` they apply to every target of the project; a target no glob matches
is held to the machine's floors.

A project can only raise a floor. A job is held to the larger of the machine's
value (its default when the key is absent) and the project's, so where the
machine has a floor off (`0`), any project value turns it on for those
targets. A project value below the machine's is refused when the config loads,
and so is a soft floor below the fail floor it sits above. Set the soft floor
with the fail floor: one left below it never fires, and the job fails without
first waiting for maintenance.

The raised floors count everywhere the machine's do for that job: the failure,
the wait for maintenance, and a job sent to a runner, which is judged against
this machine's `preflight:` and the project's together. A workflow's job is
held to the highest floors of its steps. The engine floors need `docker` in
the project's [`tools:`](#tools). A `disk_full` from a raised floor says so:
`… below preflight.docker_min_free 45GB, the project's floor
(projects.apps.preflight.docker_min_free)`. `skram doctor` and `skram runner
check` belong to no project and show the machine's floors.

### A soft floor

Failing a job on a nearly full disk is a last resort, so there is a floor
above it. When a job on this machine starts and the volume holding Skram's
data directory has less free than `reap_below:`, or the Docker engine's
storage has less than `docker_reap_below:`, Skram does not start the job. It
queues one [`skram maintain`](troubleshooting.md) job ahead of it (the one
already waiting, if there is one) and puts the job back at the head of its
lanes right behind it. When maintenance has run, the job starts, and it is
never sent back: if the disk is still low, it runs anyway, and below
`min_free_disk:` it fails as `disk_full` as before. A job also starts without
waiting when a maintenance job for that machine finished in the last 30
minutes.

The job's log carries one line, `waited for maintenance <job> (<time>)`, and
`skram explain` names that job; while the job waits, `skram queue list` and
`skram status --json` show `waited_for` on it. A job that shares no lane with a
project that uses Docker has nothing to wait for and runs. A job sent to a
[runner](runners.md#a-runners-soft-floor) is judged the same way, against
these floors, from what the runner's first answer measured.
`SKRAM_REAP_DISABLE=1` in the processor's environment turns it off.

### Reaping once before failing

When a floor is short (the host's `min_free_disk:` or the engine's
`docker_min_free:`) and the [`reaper:`](#reaper) block is on (`enabled:
true`), Skram reaps once on the machine the job was
about to start on, then measures again. It is the same reap `skram reap`
runs, with the block's `unused_after:`, `keep:` and
`cache_budget:`, under its `timeout:`. On a runner it runs there, with this
machine's block, before anything is sent.

The reap is part of the job's own check: it is never a queued item, takes no
lane, and runs at most once per job. Its output is in the job's log as a
step of its own, named `reap` (events tagged `remedy`). With room after it,
the job starts as usual and its log begins with that step. Still short, the
job fails with `disk_full`, and `reason_detail` ends with what was tried,
for example `…, below preflight.docker_min_free 10GB; a reap was tried first
and freed 1.2GB`.

A `docker_down` engine is never reaped: the job fails at once. With no
`reaper:` block, `enabled: false`, or
`SKRAM_REAP_DISABLE=1` on the machine that runs the queue, nothing is reaped
and the job fails as soon as the floor is short.

### The Docker engine

A job of a project whose [`tools:`](#tools) names `docker` gets two more
checks, on the same machine and at the same moment. "Docker" means whatever
engine the `docker` program's current context reaches there: Docker Desktop,
OrbStack, or a plain daemon. Skram names the engine and the context in the
job's `reason_detail`, so on a machine with both Docker Desktop and OrbStack
you can see which one a job reached. Ephemeral targets and projects without
`docker` in `tools:` never call `docker` here.

- **The engine answers.** `docker info` must answer within 30 seconds (a fixed
  limit). An engine that is stopped, starting, or hung fails the job at once
  with reason `docker_down`; `reason_detail` names the machine, the context,
  and the engine's own error line, for example `this machine (studio): the
  Docker engine through context desktop-linux did not answer: Cannot connect
  to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon
  running?`. Before failing, Skram tries to [start it
  once](#starting-a-stopped-engine). A dead engine is never reaped.
- **The engine's storage has room.** Docker Desktop and OrbStack keep images,
  containers, volumes and build cache inside a virtual machine's disk, which
  can fill while the Mac's own disk shows plenty free. Skram reads that disk
  image's size and how much of it is written (no image is pulled and nothing
  runs in the engine), capped by the free space of the volume the image sits
  on. Below `docker_min_free:` the job fails with reason `disk_full`, and
  `reason_detail` says it is the Docker engine's storage, with the engine,
  the context, the disk image, the free space and the floor.

Skram measures the engine's storage for Docker Desktop (its disk image at
the default location or the one set in its settings) and OrbStack (its
`data.img.raw`, or `data.img` in an older one), and for a plain daemon on Linux whose data root is on the same
machine. Any other engine (a remote context, a VM tool Skram does not know,
a disk image it cannot find) is "not measured": only the answer is checked.

### Starting a stopped engine

When the engine does not answer, Skram starts it once on the machine the job
was about to start on, then waits for `docker info` to answer, for up to
`docker_start_timeout:` (default 2m) in all. Docker Desktop (the
`desktop-linux` context, or any context where the `docker desktop` plugin
answers) gets `docker desktop start`; OrbStack (the `orbstack` context) gets
`orbctl start`. Any other engine (a plain daemon, colima, a remote context) is
not started. A start command that hangs is ended at the timeout.

The attempt is part of the job's own check: it is never queued, nothing waits
for the engine beyond that one bounded attempt, and its lines are in the
job's log as a step of its own, named `start-docker` (events tagged
`remedy`): one when the start is attempted, one when the engine answers or
the wait runs out. An engine that answers goes on to the rest of the
preflight (its storage floor, and the [reap](#reaping-once-before-failing))
and the job starts as usual. One that still does not answer fails the job
with `docker_down`, and `reason_detail` ends with what was tried, for example
`…; a start of the Docker engine was tried first (docker desktop start): the
engine did not answer within 2m0s of docker desktop start`. On a
[runner](runners.md) the start runs there, with this machine's
`start_docker:` and `docker_start_timeout:`, before anything is sent; a
runner whose Skram cannot start an engine fails the job with `docker_down`
and nothing pushed. `start_docker: false` turns the attempt off.

## `retention:`

How much job history [`skram prune`](#logs_dir-and-queue_dir) keeps.

```yaml
retention:
  max_size: 10GB
  older_than: 720h
  keep_failed: 2160h
```

| Key | Default | What it does |
| --- | --- | --- |
| `max_size:` | `10GB` | a budget for all job directories together, written like `min_free_disk:`. A job directory counts whole, its `artifacts.tar.gz` included; so does one with no readable `status.json`, though that one is never removed. After the age rules, if more than the budget is left, `skram prune` removes the oldest completed jobs first, then the oldest failed and killed ones, until the rest fit. `0` turns the budget off |
| `older_than:` | `720h` | how long completed jobs are kept, a duration such as `168h` |
| `keep_failed:` | `2160h` | how long failed and killed jobs are kept |

A running job and a job the live queue still refers to are never removed, even
over budget; if only those are left, the budget stays exceeded. The flags
`--older-than`, `--keep-failed` and `--max-size` override the file for one run,
and the file overrides the defaults. `skram prune --dry-run` reports what it
would remove and how much space that frees.

## `repos:`

A repo is one upstream, with the checkouts of it on this machine. The block
says what is true inside those checkouts: which projects apply there, and
which vault namespaces are in scope.

```yaml
repos:
  my-app:
    remote: my-org/my-app
    paths: [~/dev/my-app, ~/work/my-app]
    projects: [api, web]
    default: api
  local-ops:
    paths: [~/dev/ops-*]
    projects: [infra]
```

The entry name must match `^[a-z0-9][a-z0-9-]*$`. An entry needs `remote:` or
at least one path.

| Key | Default | What it does |
| --- | --- | --- |
| `remote:` | none | the upstream: `owner/name` (GitHub assumed) or any git URL. It is matched against a checkout's `origin` after normalizing, so the SSH and HTTPS spellings, with or without `.git`, are the same repo. Two entries may not name one remote |
| `paths:` | empty | checkouts on this machine. `~/` expands, `*`, `?`, and `[…]` match, and each path must be absolute. They identify a repo that has no origin, and they are the list `install-rules` and `doctor` walk |
| `projects:` | empty | the projects that apply inside a checkout. Each must exist under `projects:`. A project whose `path:` is inside the checkout applies as well, without being listed |
| `default:` | none | the project to pick when several apply. It must exist under `projects:` |
| `color:` | worked out from the repo's name | the repo's color on the Visual tab of `skram tui`: `lime`, `cobalt`, `rose`, `cyan`, `magenta`, `jade`, or `violet`. Anything else is an error when the file loads, and the error lists the seven |

What the block changes:

- `skram run <target>` with no project name works inside a checkout: the
  project is the one that applies there, or `default:` when several do. With
  several and no default, the run is refused and the candidates are named.
  Inside a checkout other than the project's `path:` (a worktree, a second
  clone), the run happens in that checkout.
- The guard's `make`, `task`, `just`, `kubectl`, and `docker` rules, and the
  `allow:` patterns, use the projects that apply where the command runs.
- `skram agent install-rules` visits every path listed here, plus the git root
  of every project's `path:`, plus each of those checkouts' own linked
  worktrees, and writes the machine-local agent files there.
- `skram doctor` reports an entry whose remote no checkout on this machine
  matches, and a path whose spelling differs from the one on disk.

`repos.<name>.namespaces` is in the schema for Skram Vault, which reads it.
Skram passes it through untouched and never validates it.

## `logs_dir:` and `queue_dir:`

```yaml
logs_dir: ~/.local/share/skram/logs
queue_dir: ~/.local/share/skram/queue
```

Those are the defaults, with `$XDG_DATA_HOME/skram` in place of
`~/.local/share/skram` when that variable is set. Both directories are created
the first time they are used; until then `skram doctor` notes them as not
created yet, which is not an issue.

`logs_dir:` holds one directory per job, named with the job id, containing
`raw.log` (everything the job printed), `events.jsonl` (one JSON object per
line), and `status.json` (project, target, actor, exit code, timing). Job
history, and so every estimate, is read from these directories, and
`skram prune` removes the old ones, and keeps the rest under
[`retention:`](#retention)'s size budget.

`queue_dir:` holds `queue.json` (the items, the hold, the drain flag), the
lock file that guards it, `queue-history/` (archived queue files), and
`queue-processor.log`.

Point everything that shares a resource at one `queue_dir:`. Two settings mean
two queues, two processors, and two jobs on the same resource at once.

## `runners:`

```yaml
runners:
  build-box: {}
  studio:
    ssh: me@studio.example.net
    tools: [node, pnpm, docker]
    prune_after: 168h
```

The machines `skram run --runner <name>` may send a job to, by name. `ssh:` is
the destination handed to the SSH program; it defaults to the name. `local`
is reserved for this machine. What a runner receives and keeps is in
[Runners](runners.md).

`tools:` names the commands that runner's jobs need on its login-shell
`PATH`, as bare command names (`node`, not a path). Skram asks the runner
for them when it checks it (`skram doctor`, and before each job it sends),
and reports each one missing; a job is still sent when one is missing, with
a warning in its events, so a stale list never fails a job. A project's own
[`tools:`](#tools) is the list that fails a job. Empty by default.

`prune_after:` is how long that runner keeps a worktree nobody has used and a
job's files after they came home, as a duration (`72h`, `168h`). Default
`72h`; `0` keeps everything. Each job sent to the runner removes what is older,
and a removed worktree's ignored files go with it. See
[Runner storage](runners.md#runner-storage).

## `accept_runner_jobs:`

```yaml
accept_runner_jobs: false
```

Default `true`. Set on a machine other machines send jobs to (a
[runner](runners.md)), `false` makes it decline every one: the job fails at
once with reason `runner_declined` on the machine that sent it. Only the file
at the default path counts, read by the Skram that runs jobs there, and a
missing or unreadable file accepts. See [Declining runner
jobs](runners.md#declining-runner-jobs).

## `agents:`

```yaml
agents:
  transcripts: false
```

Default `true`. Each time the machine's event feed is read (`skram events`, or
every few seconds while the Visual tab of `skram tui` is on screen or
[`skram visual`](how-it-works.md#the-visual-on-another-screen) is being asked
for its document), Skram first
reads what is new in Claude Code's session transcripts on this
machine (`~/.claude/projects`, or `$CLAUDE_CONFIG_DIR/projects`) and adds the
agents' activity to the feed: sessions, prompts, slash commands, tool calls,
subagents, background shells (that one started and ended, and its id), skills and
turn ends. It copies only names and short labels: a tool's name, a file's base name, a command's first word, a subagent's type and
description. Prompts, messages, tool input and tool output never enter the
feed, with one exception: when an agent's `skram run` call (the `run` tool of
the Skram MCP server, or a shell command `skram run …`) enqueues jobs, the
call's entry carries the queue item ids it made (`item`, or `items` for several),
so a queued job can be tied to the agent that queued it. Nothing else of the
result is kept. `false` turns the reading off, and the Visual tab then shows no
agents and every job in silver; `skram visual`'s document has no agents either.

## `tui:`

```yaml
tui:
  visual:
    accent: '#ff5fd2'
```

The Visual tab of `skram tui` draws each machine its own scenery, worked out
from the machine's name: `SKRAM_MACHINE` when it is set, else on a Mac its local
host name (System Settings → General → Sharing), else its host name up to the
first dot. The name gives the sky, the sun, the
skyline and the trees. The same name always gives the same scenery.

`accent:` replaces the scenery's accent color, for two machines that look too
much alike: in the race the line of the horizon and the marks beside the road, in
the office the machine's name. The sky and the sun stay, and so do the colors that mean
something, such as a lane's, a pass and a failure. Write it as `'#rrggbb'`, in
quotes, because `#` starts a comment in YAML. Anything else is an error when
the file loads. It takes effect the next time `skram tui` starts. Unset by
default.

## Blocks another product owns

`vault:`, `tunnel:`, and `chat:` belong to Skram Vault, Skram Tunnel, and Skram
Chat. Skram reads none of them and complains about none, so one file can
configure all four products.

## Keys that are now errors

These were removed before the first public release. Skram refuses to load a
file that still has one, rather than ignoring it, so an old file fails with a
message instead of a surprise.

| Key | What to do | Message |
| --- | --- | --- |
| `consumers:` | delete it | `config: 'consumers' is no longer supported; delete it (embedders are not checked by doctor any more)` |
| `cursor:` | delete it. Skram writes no editor-specific files into a checkout | `config: 'cursor' is no longer supported; skram writes no per-repo tool config (see docs/agent-setup.md in the skram repository)` |
| `projects.<name>.rules_dir` | list the checkout under `repos.<name>.paths` | `config: projects.my-app.rules_dir is no longer supported; list the checkout in repos.<name>.paths` |
| `projects.<name>.rules` | delete it. Skram installs no skills | `config: projects.my-app.rules is no longer supported; skram installs no skills (see docs/agent-setup.md in the skram repository)` |
| `projects.<name>.cursor` | delete it, like the top-level key | `config: projects.my-app.cursor is no longer supported; skram writes no per-repo tool config (see docs/agent-setup.md in the skram repository)` |

## Checking the file

```bash
skram doctor                    # projects, paths, targets, data directories
skram discover                  # every project with the targets it exposes
skram discover --json           # the same, with resources, inputs, and the ephemeral flag
skram discover -C ../my-app--feature   # read a worktree's own files for its repo's projects
```

`skram doctor` is the one to run after an edit. It reports a path that does
not exist, a backend file it cannot find, an `expose:` or `ephemeral:` name
that is not a target, a repo with no checkout here, an input with no default
directory here, and a path whose casing differs from disk.

Back to the [documentation index](README.md), or the
[README](../README.md) for installing Skram and the first loop.
