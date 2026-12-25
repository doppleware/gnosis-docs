<!-- Mirrored from the gnosis source repository by scripts/sync_public_docs.py — edit it there. -->

# Getting started with gnosis

gnosis turns your coding-agent sessions (Claude Code, Cursor, GitHub Copilot, Codex) into a
knowledge base your agents look things up in before they edit. You can run it from the Air VS Code
plugin, from the terminal on its own, or both. This page helps you pick a path and the options
that go with it.

## Pick a path

| | With the Air plugin | Terminal only | Both |
|---|---|---|---|
| You run | open the project in the plugin | `gnosis install`, then `gnosis instrument <project>` | the plugin, plus your own `gnosis instrument <project>` |
| Knowledge for your agents | yes | yes | yes |
| Kept fresh by the watch daemon | yes | yes (`gnosis watch`) | yes |
| Agent tools (start tasks, messages, queue) in **plugin chats** | yes | — | yes |
| Agent tools in **terminal sessions** | no | yes | yes |
| Main-checkout edit guard | no | only if you add the `worktree-isolation` module | no |
| Background triggers (merge watch, auto-retrospective, knowledge sync) | yes | after `gnosis config set-trigger-owner gnosis` | yes |
| In-terminal UI | — | the Claude Code console mod | both |

### 1. With the Air VS Code plugin

Install the Air extension and open a project. The first-run wizard signs you in, installs the
companion tools and asks which LLM to use. Opening a project then sets up the **knowledge part**
for it:

- the knowledge prompt that makes a lookup step 1 of every task;
- the knowledge skills, the explorer subagent and the skill pack;
- permission for agents to run `gnosis knowledge` without asking;
- the watch daemon that keeps the knowledge base current, and the code index.

The plugin's own chats (Claude Code, Cursor, Copilot, Codex) also get tasks and messages between
agents, the task queue, `/new-task`, canvases, per-turn notes, and the worktree rules with the edit
guard. Automatic review and the automatic retrospective are off until you turn them on.

**Your terminal sessions get the knowledge part only.** Opening a project in the plugin does not
otherwise change how a `claude`, `agent`, `copilot` or `codex` you start in a terminal works: no
agent tools, no per-turn notes, no worktree rules. Add them yourself with path 3.

### 2. Terminal only (no plugin)

```bash
uv tool install gnosis-air        # or: pipx install gnosis-air
gnosis install                    # sign in, install the companion tools, choose where code search runs and the LLM
cd ~/projects/my-app
gnosis instrument                 # set this project up (default modules, below)
```

`gnosis instrument` writes the knowledge part, the optimizations and shared-storage wiring, and the
agent tools, and starts the project's watch daemon. Start a new agent session afterwards; running
sessions do not pick the changes up.

- **Agent tools in a terminal.** Claude Code, Cursor, Copilot and Codex sessions in the project can
  start tasks, message them, queue requests and stop or resume them. Claude Code also gets
  `/new-task`. Copilot and Codex load the tools only once you trust the folder in that CLI (run it
  in the project once and accept). Details: [Agent tools in a terminal session](agent-tools-in-the-terminal.md).
- **Background triggers.** The merge watch, the automatic retrospective, lessons consolidation and
  the knowledge auto-sync run in the watch daemon once you hand them to gnosis:
  `gnosis config set-trigger-owner gnosis`.
- **Work grouping.** Without Air, gnosis groups the sessions working on one change by their git
  branch and pull request. Air worktree groups are one optional way to group them.
- **An in-terminal UI.** `gnosis console-mod try` (or `install`) adds a Gnosis pane to Claude Code:
  review findings, knowledge, tasks, triggers, pipeline health and spend.

The whole terminal setup, step by step: [Using gnosis without the Air plugin](without-the-plugin.md).

### 3. Both

Use the plugin for its chats, and run `gnosis instrument <project>` yourself in each project where
you also want the agent tools in terminal sessions. The plugin never adds them for you, and its
own remove leaves them in place. Both kinds of session see the same task list.

## Choose what a project gets

`gnosis instrument` installs **modules**. Each one installs, is recorded and is removed on its own.

| Module | What it adds | Who gets it | Default |
|---|---|---|---|
| `knowledge` | knowledge prompt, skills, explorer subagent, permission to run `gnosis knowledge`, watch daemon, code-index registration | every session in the project | yes |
| `search` | no files; semantic code search (jbcontext) for the project: the knowledge files name `search-code` and the code is indexed. `--no-search` (any run) turns it off when jbcontext is not set up or cannot run: agents then use recorded knowledge instead; `--modules search` turns it back on | every session in the project | yes |
| `optimizations` | nothing at first; holds the standing directions you later apply from an optimization | every session in the project | yes |
| `shared-kb` | no project files; sharing is set up per machine (`gnosis shared-kb …`) | — | yes |
| `agents` | the agent tools for terminal sessions of Claude Code, Cursor, Copilot and Codex, plus `/new-task` for Claude Code | terminal sessions | yes, when **you** run `gnosis instrument`; the plugin never installs it |
| `worktree-isolation` | a hook that denies edits in the main checkout (agents create worktrees with `git worktree add`; the air-worktree tool is retired) | every session of the project once you install it; otherwise only plugin chats | no (opt in) |

```bash
gnosis instrument                                                # a bare run: the default set plus what the project already has
gnosis instrument . --modules agents                             # add one module (installs are additive)
gnosis instrument . --modules worktree-isolation --isolation-scope branch   # opt in to the edit guard
gnosis instrument . --status                                     # what is installed, what is available, the command that adds it
gnosis instrument . --modules agents --remove                    # take one module away; later bare runs leave it off
gnosis instrument . --remove                                     # take everything away and stop the watcher
```

`--isolation-scope` sets what a session given no scope follows: `worktree` (the default: edits to
the main checkout wait until the session has its own worktree), `branch` or `agent`.

Other things to know:

- **Your repository's tracked files are never modified.** Everything gnosis writes into a project is
  new and listed in `.git/info/exclude`, so `git status` stays clean. Removing a module takes away
  what it wrote and keeps your own content.
- **Upgrades refresh, never add.** After you upgrade gnosis, the project's watch daemon refreshes the
  files of the modules the project already has. It never adds a module; `--status` lists what is
  available.
- **Every project at once.** `gnosis instrument --user` writes the knowledge part into your home
  folder for every project instead (no watch daemon, no agent tools). It is also the only way Codex
  gets the knowledge prompt, because Codex has no project-level prompt file.
- **Knowledge gates.** `--hooks` adds reminders that nudge an agent to search before it greps or
  edits; `--hooks-mode deny` blocks until it has.

Every file each module writes, and why: [What changes on your machine](instrumentation-guide.md).

## Choose the LLM

gnosis needs an LLM to analyse sessions (your agents' own work is not affected). `gnosis install`
asks once; change it any time:

```bash
gnosis install --only llm                                  # pick again: JetBrains AI, Cursor, Anthropic or Copilot
gnosis install --only llm --llm anthropic --llm-key sk-ant-…
gnosis config set-provider copilot                         # make another configured provider the default
gnosis task analyze 7 --provider anthropic                 # one command on another provider
```

Sign-in and LLM details: [`gnosis install`](install-flow.md), [GitHub Copilot](github-copilot-provider.md),
[Cursor](cursor-provider.md).

## Choose where code search runs

Semantic code search computes its embeddings on the Air Context server unless you choose this machine:

```bash
gnosis install --context local     # on this machine: MLX on Apple silicon Macs, llama.cpp elsewhere
gnosis install --context remote    # back to the Air Context server
gnosis install --status            # components.jbcontext.inference: where, runtime, ready
```

`--context local` downloads the runtime and models once (about 1.7 GB on an Apple silicon Mac), then
switches the setting for the whole machine. The index is then built on this machine; the watch daemon
builds it for the projects it watches. You still need the JetBrains sign-in. In the Air plugin the same
choice is the Settings tab's Semantic Code Search: Local, and the plugin runs this command for you.
Details: [`gnosis install`](install-flow.md).

## Check that it works

```bash
gnosis install --status            # companion tools, sign-in, LLM choice, watch daemon
gnosis instrument . --status       # this project's modules and agent CLIs
gnosis watch status                # is the daemon running
gnosis knowledge search "why did we pin the parser version"   # ask the knowledge base
```
