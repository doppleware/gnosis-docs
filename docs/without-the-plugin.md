<!-- Mirrored from the gnosis source repository by scripts/sync_public_docs.py — edit it there. -->

# Using gnosis without the Air plugin

Every part of gnosis runs from the terminal: knowledge, optimizations, shared storage, retrospectives
and the agent tools. You need neither the Air VS Code plugin nor Air worktree groups. This page walks
through the terminal setup in order. For an overview of all three ways to start (plugin, terminal,
both), see [Getting started](getting-started.md).

## 1. Install and set up gnosis

```bash
uv tool install gnosis-air        # or: pipx install gnosis-air
gnosis install                    # sign in, install the companion tools, choose the LLM
```

What `gnosis install` does, step by step: [`gnosis install`](install-flow.md).

## 2. Set up a project

```bash
cd ~/projects/my-app
gnosis instrument                 # knowledge, optimizations, shared-kb and agents
gnosis instrument . --status      # what is installed, and what is available to add
```

A bare run installs the default modules and starts the project's watch daemon. Pick modules
yourself with `--modules`:

```bash
gnosis instrument . --modules knowledge,optimizations,shared-kb          # without the agent tools
gnosis instrument . --modules worktree-isolation --isolation-scope branch   # opt in to the main-checkout edit guard
gnosis instrument . --modules worktree-isolation --remove                   # take only that module away
```

Modules install and remove independently, and a later bare run replays the set the project has.
What each module adds: [Getting started, "Choose what a project gets"](getting-started.md#choose-what-a-project-gets).
Every file it writes: [What changes on your machine](instrumentation-guide.md).

Keep the knowledge base current with the watch daemon. `gnosis instrument` starts it for the
project; you can also run it yourself:

```bash
gnosis watch start                # detached daemon
gnosis watch status               # is it running, and what is it doing
gnosis watch stop
```

## 3. Let the daemon run the background triggers

The merge watch, the automatic retrospective, lessons consolidation and the knowledge auto-sync
run in the watch daemon once gnosis owns them:

```bash
gnosis config set-trigger-owner gnosis                  # the default, `plugin`, leaves them to the Air plugin
gnosis config set-auto-retrospective on                 # a retrospective when a unit's last branch merges
gnosis config set-retrospective-consolidation on        # record when a lessons-consolidation pass is due (on by default)
gnosis config set-knowledge-auto-sync on                # export and import shared knowledge every 30 minutes
gnosis config set-knowledge-import-only-merged on       # auto-sync imports only merged units
gnosis config set-shared-storage-repo <repo>            # the team repository auto-sync needs
gnosis config show                                      # every saved setting
gnosis watch status --format json                       # `triggers`: owner, switches, last and next run
```

The switches act only while the owner is `gnosis`. `gnosis watch status` only reads; it calls no
LLM, git or GitHub.

## 4. How sessions are grouped

gnosis groups the sessions working toward one change into a **work unit**. Without Air, a unit is a
git branch (and the pull request opened from it); a repository's default branch is never a unit. A
branch reused after it merged starts a new unit. Air worktree groups are one optional kind of unit.

```bash
gnosis work-unit list --kind branch           # every branch unit gnosis knows, newest first
gnosis work-unit show <ref>                   # its members, pull request and conversations
gnosis work-unit of <conversation # or path>  # the units one conversation belongs to
gnosis config set-work-units-provider branch  # ignore Air worktree groups
```

A unit is named by a ref such as `branch:<project key>:<branch>`, `pr:<project key>#<n>` or
`group:<group id>`. A bare branch name, PR number or group name works too. The setting
`work_units.provider` is `auto` by default: an Air group where Air registered one, else the branch.

Every command that works on a group takes `--unit <ref>`.

## 5. Retrospectives

```bash
gnosis retrospective run --unit <ref> --format jsonl   # progress events as they happen
gnosis retrospective status                            # every run that is running now
gnosis retrospective status <id>                       # state, progress and outcome of one run
gnosis retrospective stop <id>                         # end it; debriefs and spend so far are kept
```

## 6. Share knowledge with a team

```bash
gnosis knowledge export --unit <ref>       # file every not-yet-shared item of the unit
gnosis knowledge import --unit <ref>       # bring a teammate's items in
gnosis knowledge unit-tasks --unit <ref>   # what the unit already ran, with its decisions
gnosis knowledge search "<question>" --unit <ref> --mode hybrid
```

## 7. Agent tools in a terminal session

The `agents` module (part of a bare `gnosis instrument`) gives terminal sessions of Claude Code,
Cursor, Copilot and Codex the same agent tools the plugin's chats have: start a task, get its report
back, park a request for later, stop or resume a task. Claude Code also gets `/new-task`.

```bash
gnosis instrument . --modules agents      # add them to a project set up without them
gnosis agents list                        # every task, with its live state
```

Copilot and Codex load the tools only once you trust the project folder in that CLI. How tasks are
placed, how reports arrive and what stays plugin-only:
[Agent tools in a terminal session](agent-tools-in-the-terminal.md).

## 8. A UI inside Claude Code

```bash
gnosis console-mod try        # one claude session with the Gnosis pane, nothing installed
gnosis console-mod install    # load it in every claude session
```

The Gnosis pane (`/gnosis`) shows review findings, recorded knowledge, tasks, triggers, pipeline
health and spend.
