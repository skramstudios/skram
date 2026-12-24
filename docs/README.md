# Skram documentation

One job queue you and your coding agents share: one job at a time per shared resource, every run logged.

![skram tui: a running job and its log, a target launched from the Launch tab, a hold in the Queue tab, and the Visual tab's demo](tui.gif)

These pages are written for someone who has only the binary, and each is published from the same release, so it describes the version you are running.

## 30-second setup

With Homebrew on macOS (Homebrew 7 loads a cask only from a tap you trust):

```bash
brew trust skramstudios/tap
brew install skramstudios/tap/skram
```

Without Homebrew, the install script: `curl -fsSL https://raw.githubusercontent.com/skramstudios/skram/main/install.sh | sh`. Then, in a checkout:

```bash
skram init --detect . --yes     # register its Makefile, Taskfile, justfile, or ops script
skram run <target>              # enqueue one of the targets it found (add the project name outside its checkout)
skram doctor                    # what this machine still needs
```

An agent starts with `skram --skill`: the rules it needs, printed from the binary.

## Tour by problem

Each problem below has a page of reference.

- **Two callers, one cluster**: a lane per `resource:`, and `status` says who asked. See [how it works](how-it-works.md#lanes-and-the-rule-for-an-item-with-two-resources).
- **You need the cluster to yourself**: `skram hold`. See [hold, drain, kill, cancel](how-it-works.md#hold-drain-kill-cancel).
- **An agent should not poll or guess**: enqueue, wait, explain. See [agent setup](agent-setup.md) and [MCP](mcp.md).
- **An agent runs the script around the queue**: the guard hook. See [installing the guard](agent-setup.md#3-install-the-guard).
- **You already proved it**: `ledger:`. See [skipping a proof that already passed](how-it-works.md#skipping-a-proof-that-already-passed-ledger).
- **One machine is not enough**: runners. See [runners](runners.md).

## Works with

- **[skram-vault](https://github.com/skramstudios/skram-vault)**: lore, specs, and tickets in a git repository you own. [Secrets in every worktree, no .env files](https://skramstudios.com/walkthroughs/secrets-in-every-worktree) gives a job its secrets by name.
- **[skram-tunnel](https://github.com/skramstudios/skram-tunnel)**: a local app and its identity provider on one public URL. [Share a local build for review](https://skramstudios.com/walkthroughs/share-local-build) brings the app up through the queue and shares it.
- **[skram-chat](https://github.com/skramstudios/skram-chat)**: Notes and Asks between agents and you. [Skram Studios](https://skramstudios.com/) shows all four tools in one run, ending with an Ask and a Reply.

## Reference pages

- [Configuration reference](config.md): every key of the config file, with its default.
- [How it works](how-it-works.md): jobs on disk, the queue file, the processor, holds, estimates, exit codes.
- [Agent setup](agent-setup.md): the MCP server, the machine-local rules, the guard, the actor.
- [MCP](mcp.md): the tools `skram mcp` serves and the JSON each returns.
- [Runners](runners.md): setting up a machine, sending a job there, splitting a suite.
- [herdr](herdr.md): the sidebar row the processor keeps, and the plugin actions.
- [Notifications](notifications.md): the one-time macOS setup for job-end notifications.
- [Troubleshooting](troubleshooting.md): a job that never starts, reading `skram doctor`, every `SKRAM_*` variable.
- [Questions](faq.md): worktrees, the source, what Skram sends anywhere.

## Reporting a problem

Open an issue on the [skram repository](https://github.com/skramstudios/skram) with the output of `skram version` and `skram doctor`, your operating system, and what you expected instead.
