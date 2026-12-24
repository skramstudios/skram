# Skram

**One job queue you and your coding agents share: one job at a time per shared resource, every run logged.**

Several checkouts, a couple of agent sessions, and you all build, deploy, and test against one cluster, one Docker daemon, one port 3000. Skram puts a lane in front of each shared resource so work queues instead of colliding. It is not CI and it never picks a machine for you; it is the queue for what you cannot sandbox.

![skram tui: a running job and its log, a target launched from the Launch tab, a hold in the Queue tab, and the Visual tab's demo](docs/tui.gif)

## 30-second setup

**1. Install.** With Homebrew on macOS (Homebrew 7 loads a cask only from a tap you trust):

```bash
brew trust skramstudios/tap
brew install skramstudios/tap/skram
```

Or the install script, for macOS and Linux on amd64 and arm64; it checks the release's `checksums.txt` and puts `skram` in `~/.local/bin`:

```bash
curl -fsSL https://raw.githubusercontent.com/skramstudios/skram/main/install.sh | sh
```

**2. Register a project.** A Makefile, Taskfile, justfile, or a shell script with one column-0 `case` arm per target works as it stands. Run this in the checkout; `--yes` writes the entry to `~/.config/skram/config.yaml` without asking (without it a terminal asks, and a non-terminal writes nothing):

```bash
skram init --detect . --yes
```

```text
Detected /tmp/sam/dev/web (git root)
  script:    ops.sh                   3 targets   ← proposed

projects:
  web:
    path: /tmp/sam/dev/web
    script: ops.sh
Added project web (script: ops.sh, 3 targets).
Next: skram discover · skram run web <target> · skram agent install-rules --projects web
Hint: add `ephemeral: [status]` under web so those read-only targets run immediately, without the queue.
```

**3. Run a target.**

```bash
skram run web deploy
```

```text
Queue processor started (PID 30595)
Queued web/deploy (item q_ee4f6bf4, 1 pending)
Estimate: no history yet for this command — this run seeds it.
Run 'skram logs -F' to follow output.
```

`skram doctor` checks the machine and is the first thing to run after any config edit.

`skram tui` opens the screen above: running jobs and their logs, every finished job, the queue, a [picture of the machine at work](docs/how-it-works.md#the-tuis-visual-tab), and a tab to launch from. `skram tui --visual --demo` plays the picture with nothing running. The cask installs shell completions, and `skram completion zsh` prints one on demand.

Targets listed under `ephemeral:` (read-only ones such as `status`) run at once, with no queue ([ephemeral targets](docs/how-it-works.md#ephemeral-targets-and---now)). To let agents use skram, follow [agent setup](docs/agent-setup.md).

## Tour by problem

### Two callers, one cluster

Two projects deploy to the same cluster, so they name the same `resource:` in the config. The second run waits its turn, and `status` says who asked for each.

```yaml
projects:
  apps: {path: ~/dev/api, script: ops.sh, resource: kind-dev}
  web:  {path: ~/dev/web, script: ops.sh, resource: kind-dev}
```

```text
$ skram run apps deploy
Queue processor started (PID 28506)
Queued apps/deploy (item q_707cb14c, 1 pending)
Estimate: no history yet for this command — this run seeds it.
Run 'skram logs -F' to follow output.
$ skram run web deploy
Queued web/deploy (item q_7cea1397, 1 pending)
Estimate: no history yet for this command — this run seeds it.
Run 'skram logs -F' to follow output.
$ skram status
Running:
  apps/deploy  J20261129_152527_5f6f27  (PID 28506, 0s elapsed)  running  by sam
    Lane: kind-dev

Queue: 1 pending, 1 running, 0 completed, 0 failed
Processor: running (PID 28506)
ETA: no queue estimate yet (1 pending, 1 without history)
```

A worktree or another clone of the repo runs its own files, in the same lane. The recording shows two callers enqueueing the same target, one from its own worktree, then a hold with a reason and `status` naming who asked.

![Two callers enqueue the same target, one from its own worktree, then a hold with a reason and status naming who asked](docs/demo.gif)

See [lanes](docs/how-it-works.md#lanes-and-the-rule-for-an-item-with-two-resources) and [running in another checkout](docs/how-it-works.md#running-in-another-checkout--c).

### You need the cluster to yourself

`skram hold` keeps every new job from starting, for everyone, until `skram release`, and a caller who enqueues during the hold is told why. With `--json` the same enqueue reports `"held": true`, so an agent stops and says so instead of blocking.

```text
$ skram hold --reason "upgrading the cluster"
Queue held by sam: upgrading the cluster
Processor will stop after the current item.
$ skram run apps deploy
Queued apps/deploy (item q_eb44999b, 2 pending)
HELD by sam: upgrading the cluster — starts after 'skram release'
Estimate: no history yet for this command — this run seeds it.
Run 'skram logs -F' to follow output.
$ skram release
Released (held by sam for 0s: upgrading the cluster)
```

To keep one lane and leave the rest of the queue running, `skram hold --lane <lane> --for 40m --reason "…"` holds that lane for your own jobs and ends by itself.

See [hold, drain, kill, cancel](docs/how-it-works.md#hold-drain-kill-cancel).

### An agent should not poll or guess

The loop is enqueue, wait, explain. `wait` blocks and exits with the job's own code, so an agent never polls; `explain` turns a failure into a reason, the tail of what the job printed, and what to run next.

```bash
skram run apps test --json
skram wait q_fe90f3ee --timeout auto
skram explain q_fe90f3ee
```

```text
{
  "item_id": "q_fe90f3ee",
  "project": "apps",
  "target": "test",
  "command": "run apps test",
  "actor": "sam",
  "pending": 1,
  "resources": [
    "kind-dev"
  ],
  "lanes": [
    "kind-dev"
  ],
  "lane_pending": 0,
  "estimate": "no history for apps/test yet — this run seeds it (other apps targets average ~4s over 2 runs)",
  "queue_eta_seconds": 4,
  "wait": "skram wait q_fe90f3ee",
  "notes": []
}
wait: --timeout auto = 10m (estimate 4s, doubled, minimum 10m)
apps/test J20261129_152539_6f2a3a  [failed] exit=1 (1s)
Error: J20261129_152539_6f2a3a failed with exit code 1
apps/test  J20261129_152539_6f2a3a  [failed] exit=1 (1s)  by sam
Lane: kind-dev
Reason: unknown — FAIL: TestLogin: expected 200, got 500
Ledger: red: recorded; only a job that exits 0 is green, so the next run of the same trees, target, and args runs
  checkout 97fe8a8c83df
Last 3 lines (all streams):
  bash /tmp/sam/dev/api/ops.sh test
  running api tests
  FAIL: TestLogin: expected 200, got 500
Next:
  - no rule recognised this failure; reason_detail is the last line that looked like an error, and the tail above has more: skram logs J20261129_152539_6f2a3a --tail 80
  - re-run: skram run apps test
```

`wait` and `run -f` exit `124` on a timeout (the job is still going: call `wait` again with the same item), `125` for an item cancelled before it ran, and `137` for one that was killed. `skram mcp` serves the same commands as MCP tools with the same JSON. See [agent setup](docs/agent-setup.md) and [MCP](docs/mcp.md).

### An agent runs the script around the queue

`skram agent guard` is a Claude Code and Cursor shell hook. It blocks the ops script, a known `make`/`task`/`just` target, and `kubectl` and `docker` mutations, and names the `skram run` line to use instead:

```text
skram: /tmp/sam/dev/api/ops.sh runs outside the queue. Use: skram run apps deploy --json, then skram wait <item_id>. Ephemeral (read-only) targets are exempt; see skram discover.
```

`skram agent install-rules` writes the rules into each checkout as a machine-local `AGENTS.local.md` that is never committed, so it works in a repository you cannot change. See [installing the guard](docs/agent-setup.md#3-install-the-guard).

### You already proved it

List a target under `ledger:` and a green run on committed trees is remembered. The same trees, target, and arguments are skipped, and the skip names the green job. `--force` runs it anyway, and `--need-greens=N` asks for N in a row.

```text
$ skram run apps test
Skipped apps/test: already green in job J20261129_152546_87f30d, <1s ago, on the same trees, target, and args.
Run it anyway: skram run --force apps test
```

See [skipping a proof that already passed](docs/how-it-works.md#skipping-a-proof-that-already-passed-ledger).

### One machine is not enough

A runner is another machine reached over SSH. Declare one with `skram runner add`. A job sent there takes its own lane and carries your uncommitted work. Its output streams back. Nothing picks a runner for you.

Send one slice of a suite to each runner with `--runner`, and the slices run at the same time. A real run needs a second machine, so the commands and their output are in the film: [Spread verification across machines](https://skramstudios.com/walkthroughs/spread-verification).

See [runners](docs/runners.md) and [splitting a suite across runners](docs/runners.md#splitting-a-suite-across-runners).

## Reference

- **[Configuration](docs/config.md)**: every key of the config file, with its default.
- **[How it works](docs/how-it-works.md)**: jobs on disk, the queue file, the processor, estimates, exit codes.
- **[Agent setup](docs/agent-setup.md)**: the MCP server, the machine-local rules, the guard, the actor.
- **[MCP](docs/mcp.md)**: the tools `skram mcp` serves and the JSON each returns.
- **[Runners](docs/runners.md)**: sending a job to another machine over SSH.
- **[herdr](docs/herdr.md)**: the sidebar row for the running job in the herdr terminal workspace manager, and the TUI as a popup.
- **[Notifications](docs/notifications.md)**: job-end notifications through herdr or macOS.
- **[Troubleshooting](docs/troubleshooting.md)**: a job that never starts, reading `skram doctor`, every `SKRAM_*` variable.
- **[Questions](docs/faq.md)**: worktrees, the source, what it sends anywhere.
- **`skram workflow`**: several targets in dependency order under `workflows:`, queued as one job that holds every lane its steps need ([configuration](docs/config.md)).
- **`skram estimate`**: what a command usually takes, and from which runs ([estimates](docs/how-it-works.md#estimates)).
- **`skram events`**: the machine's journal of queue changes, job starts and ends, and what coding agents are doing ([the event journal](docs/how-it-works.md#the-event-journal-and-skram-events)).
- **`skram visual`**: serve what the TUI's Visual tab draws as a JSON document, for another screen on your tailnet ([the Visual on another screen](docs/how-it-works.md#the-visual-on-another-screen)).
- **`skram reap`**: reclaim Docker disk space so repeated image builds cannot fill the daemon's disk ([configuration](docs/config.md)).
- **[`skram prune`](docs/config.md#logs_dir-and-queue_dir)**: remove old job directories, keeping running jobs and anything the queue refers to.
- **`preflight:`**: check free disk, the project's `tools:`, and a Docker engine before a job starts ([`preflight:`](docs/config.md#preflight)).
- **`artifacts:`**: traces and reports a job makes, packed when it ends and brought home from a runner ([`artifacts:` and `artifacts_limit:`](docs/config.md#artifacts-and-artifacts_limit)).
- **`skram dashboard`** and **`skram metrics up`**: a monitoring UI with live logs, and a Prometheus and Grafana stack ([the dashboard](docs/how-it-works.md#the-dashboard)).

## Works with

- **[skram-vault](https://github.com/skramstudios/skram-vault)** keeps lore, specs, and tickets in a git repository you own; [Secrets in every worktree, no .env files](https://skramstudios.com/walkthroughs/secrets-in-every-worktree) gives a job its secrets by name from the vault, in a second worktree.
- **[skram-tunnel](https://github.com/skramstudios/skram-tunnel)** shares a local app and its identity provider on one public URL; [Share a local build for review](https://skramstudios.com/walkthroughs/share-local-build) brings the app up through the queue and hands a reviewer the link.
- **[skram-chat](https://github.com/skramstudios/skram-chat)** carries Notes and Asks between agents and you; [Skram Studios](https://skramstudios.com/) shows all four tools in one run, ending with an agent's Ask and your Reply from a phone.

Each installs on its own and reads its own blocks of the same config file.

## Docs

The product's pages are at [skramstudios.com/skram](https://skramstudios.com/skram), and [docs/README.md](docs/README.md) is the same index in this repository.

## Licence

Apache-2.0. See `LICENSE` and `NOTICE`; `THIRD_PARTY_NOTICES.md` carries the licences of the Go modules built into the binary.
