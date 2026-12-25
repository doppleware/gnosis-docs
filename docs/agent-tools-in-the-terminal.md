<!-- Mirrored from the gnosis source repository by scripts/sync_public_docs.py — edit it there. -->

# Agent tools in a terminal session

A Claude Code session started in a terminal can hand work off to other agents, get their reports back,
park a request for later, and stop or resume tasks, with the same tools the Air plugin gives its chats.
It needs no plugin and no worktree group. Codex, Cursor and the GitHub Copilot CLI get the same tools.
The rest of the plugin-free setup is in [Using gnosis without the Air plugin](without-the-plugin.md); all the ways to start are in [Getting started](getting-started.md).

## 1. Install

You install the agent tools yourself, from a terminal: a bare `gnosis instrument <repo>`, or `gnosis instrument <repo> --modules agents` in a repository that is already set up. The Air plugin never installs them, and nothing adds them on its own: opening a project in the plugin does not change how your terminal sessions work, apart from knowledge use. They are registered for Claude Code, for Cursor when `~/.cursor` exists, for the GitHub Copilot CLI when `copilot` is on PATH or `$COPILOT_HOME` (`~/.copilot`) exists, and for Codex when it is installed (see [Codex](#codex)). Project scope only: `--user` skips this module.

```bash
gnosis instrument .                             # a person's run: includes the agent tools
gnosis instrument . --modules agents            # add them to a project set up without them (by the plugin, say)
gnosis instrument . --modules agents --remove   # take exactly that module away again
gnosis instrument . --status                    # says "available" with the command above when they are missing
```

The removal sticks: later bare runs do not add the module back to that project, until you name `--modules agents` again. A project set up before this module existed, or set up by the Air plugin, does not get it on its own: `gnosis instrument . --status` (and `gnosis install --status`) lists it as available with the command that installs it. The watch daemon refreshes the module's files after a gnosis upgrade only where it is installed.

Per project, without touching a file git tracks:

| What | Where |
|---|---|
| Claude Code: the `air` tool server | Claude Code's *local* scope: the `projects["<repo>"].mcpServers.air` entry of `~/.claude.json` (what `claude mcp add --scope local air -- gnosis agents mcp` writes). Nothing lands in the repository. An `air` entry that is not gnosis's is never replaced. |
| Claude Code: four hook scripts | `.claude/hooks/air-agents-{session-start,user-prompt-submit,post-tool-use,stop}.sh`, registered in `.claude/settings.local.json`, both git-excluded |
| Cursor: the `air` tool server | `.cursor/mcp.json` |
| Cursor: hooks and permissions | `.cursor/hooks.json`, `.cursor/hooks/air-agents-*` and `.cursor/cli.json` (lets a started task call the `air` tools), all git-excluded |
| Copilot CLI: the `gnosis-air` tool server | `.github/mcp.json` (`mcpServers.gnosis-air`, tools `gnosis-air-start_task` …; not `air`, so the Air plugin's own `air` stays untouched in its Copilot chats; `type: local`, `gnosis agents mcp`, `tools: ["*"]`) |
| Copilot CLI: hooks and the when-to-use text | the `hooks` key of `.github/copilot/settings.local.json` (sessionStart, userPromptSubmitted, postToolUse, agentStop) → `.github/copilot/hooks/air-agents-*.sh`; `.github/instructions/gnosis-agents.instructions.md`; all git-excluded. Nothing is written under `$COPILOT_HOME` |

The `.cursor/cli.json` entry (`Mcp(air:*)`) approves the `air` tools in interactive Cursor sessions too, so Cursor does not ask before an `air` call there.

If `.cursor/mcp.json` is tracked by git, gnosis leaves it alone and reports Cursor as "not active". The same holds for Copilot and `.github/mcp.json`.

**Copilot needs folder trust.** Copilot reads `.github/mcp.json` and the repository hooks only in a folder you trusted: run `copilot` in the repository once and accept "trust this folder" (saved in `$COPILOT_HOME/config.json`). Until then `gnosis instrument --status` shows Copilot as "registered, waiting for folder trust in Copilot". The instructions file loads without trust. Copilot also ignores `.github/mcp.json` while a root `.mcp.json` exists; gnosis never edits `.mcp.json` and reports Copilot as "not active" (status `shadowed`) in that case.

Start a new session in the repository afterwards; running sessions do not pick it up.

### Removing the agent tools

`gnosis instrument . --modules agents --remove` takes only this module away. A bare `gnosis instrument . --remove` takes away every module, this one included. The Air plugin's remove (`--host plugin`) takes away what the plugin installed and leaves the agent tools. Either works when the agent CLI is no longer installed, and running it twice is harmless. The removal sticks: a later bare `gnosis instrument .` leaves the module off until you name it again (`--modules agents`).

| CLI | What removal takes away |
|---|---|
| Claude Code | the `air` entry in `~/.claude.json` (this project's local scope), `.claude/hooks/air-agents-*.sh` and their entries in `.claude/settings.local.json`. The capabilities text goes with the SessionStart hook. |
| Cursor | the `air` entry in `.cursor/mcp.json`, the `air-agents-*` entries in `.cursor/hooks.json` and their scripts in `.cursor/hooks/`, and the two `Mcp(...)` allow entries in `.cursor/cli.json` |
| Copilot CLI | the `gnosis-air` entry in `.github/mcp.json` (and gnosis's own `air` entry from an earlier build), the `air-agents-*` hooks in `.github/copilot/settings.local.json` and their scripts in `.github/copilot/hooks/`, and `.github/instructions/gnosis-agents.instructions.md` (the knowledge module's Copilot instructions stay) |

Your own content in those files stays. A file you had before is written back byte for byte, unless you changed it while the module was installed. A file gnosis created is deleted once nothing else is in it. The module's lines leave `.git/info/exclude`, so a file of yours that was visible in `git status` before the install is visible again after removal. `.claude/settings.local.json` is saved before the first module writes to it, so a bare install then remove gives back your exact bytes. After removal, `gnosis install --status` lists each CLI as "not registered".

## 2. What a session gets

The tools are named `mcp__air__*`, with the plugin's names and inputs:

| Tool | What it does in a terminal |
|---|---|
| `start_task` | starts a headless agent in the background, running the same CLI as you (`claude -p`, Cursor's `agent -p` or `copilot -p`), or the one its `agent` names (`claude`, `cursor`, `codex`, `copilot`); answers only once it has started |
| `send_message_to_agent` | message between a task and the agent that started it |
| `list_agents` | the tasks this session started, with live state (`running`, `idle`, `stalled`, `exited`, `stopped`, `reported`); with `agent_id`, the tasks that agent started (e.g. the session you took over from) |
| `queue_task` | parks a request for after the current work; never started on its own |
| `stop_tasks`, `resume_tasks` | stop a task (interrupt, then end its process tree) or resume it |
| `set_task_status`, `report_progress`, `end_conversation` | recorded in the registry; shown by `gnosis agents list` and the console mod's Tasks tab |
| `render_canvas`, `get_canvas`, `update_canvas_data` | versioned HTML files; the reply gives the path and never opens a window. Not listed when the separate `air-canvas` server is registered |

Notes ride along, added by the hooks. The capabilities text comes once, at session start. On each
prompt, a terminal session of Claude Code, Copilot or Codex is told how full its context is, the
related past work the watcher found, and its work unit (the branch, and the Air worktree when
there is one), each only when it changed. Cursor gets the related work and the unit at session
start and at its next tool call, and no context note yet.
Run `gnosis watch start` for the related-work note: the daemon computes it, the hook only reads it.

For Copilot and Codex the agent tools also bring the search gate, with the same rules Claude Code
gets from the knowledge part: once per prompt it reminds the agent to run a semantic code search
before grep or find, and to look up a file's history before editing existing code. With
`gnosis instrument --hooks-mode deny` it blocks instead of reminding. Cursor has no gate yet.

## 3. Starting, nesting, joining

`start_task` needs a non-empty `goal` and `brief`; an empty one starts nothing. Where the task works:

- `nested: true`: related work. It runs in your checkout, so give it files you are not editing, and it always reports back.
- `worktree: "separate"`: unrelated work. It runs from the repository's main checkout and creates its own worktree. Its brief tells it to create the worktree natively (`git worktree add`, its host's feature).
- `join: "<name>"`: work that belongs in an existing worktree; resolved from the Air registry or the repository's linked worktrees; refused when none has that name.
- `nested` together with `separate` is refused. The same goal and brief from the same parent within 10 minutes returns the first task.

The task inherits your permission mode, because a headless agent cannot answer a prompt. It cannot
ask the user a question: its `AskUserQuestion` becomes a `question` message to you.

## 4. Reports and messages

A task reports with `send_message_to_agent` to the agent in its brief's `report-to`. How it arrives:

| Receiver | Arrives |
|---|---|
| a headless agent that is running | `question` and `blocked` at its next tool call; a report at the end of its turn |
| a headless agent that has ended | it is resumed with the message as its first turn |
| your interactive session | at your next tool call (questions), when your turn ends (reports), or with your next prompt |
| a Cursor terminal session | inside the result of your next `air` tool call (every message), after any tool call (`postToolUse`), and when a resumed task wakes it; a desktop notification when it is idle |
| a Copilot terminal session | with the hooks (trusted folder): at session start, with your next prompt (`userPromptSubmitted`), after any tool call (`postToolUse`) and when its turn ends (`agentStop` continues the turn); always inside the result of your next `air` tool call; a desktop notification when it is idle (Copilot has no local way to wake an idle interactive session) |
| a plugin chat | forwarded to the chat; held in an inbox until the plugin next starts if the chat is gone |

**An idle terminal session cannot be woken**, because no hook fires until you type. When a report
arrives for one, gnosis sends a desktop notification (macOS `osascript`, Linux `notify-send`,
Windows toast; best effort, never blocking) and the report is delivered at your next prompt. The
optional status-line segment `gnosis agents status-line` prints `air: N messages` while some wait.
Any agent may message any agent (2026-12-21): a message between two agents where neither started the other arrives as a `peer` message whose preamble names the sender. A short id works when only one agent's id starts with it (at least 6 characters).

### Branch events: CI, pull request and merge

An agent that waits on a pull request does not have to poll `gh` or CI. It subscribes, and each
meaningful change arrives in its chat as one `<air-branch-event>` turn (needs no reply), on the
same delivery path as the messages above:

```bash
gnosis agents subscribe --branch air/my-feature            # ci, pr and merge events, until merged
gnosis agents subscribe --pr 730 --events ci --until 6h    # CI only, for six hours
gnosis agents subscriptions [--all]                        # what is subscribed
gnosis agents unsubscribe sub-1a2b3c4d                     # or --branch B, or all of the session's
```

The `branch_events` tool does the same from inside a session (`action` subscribe, list or
unsubscribe), in plugin chats and in instrumented terminal sessions alike.

| Event | When |
|---|---|
| `ci_failed` | the first failed check on a pushed commit (with what still runs), and again only when the checks settle with a different failed set |
| `ci_passed` | every check of the commit passed |
| `pr_opened`, `pr_reopened`, `pr_closed` | the branch's PR opened, reopened, or closed without merging |
| `pr_ready`, `pr_draft` | the PR left draft, or went back to it |
| `pr_review` | the review decision changed (approved, changes requested, review required) |
| `pr_conflict`, `pr_mergeable` | the PR started or stopped conflicting with its base |
| `branch_merged` | git says the branch's work is on the default branch (squash and rebase merges count; the PR is only the link) |

One message per change, never one per check; changes within a minute of the last message are
folded into the next one; the same state is never sent twice. A subscription ends when the branch
merges (`--until merged`, the default), when the PR closes (`--until closed`) or after a duration,
at the latest after 7 days, and when its session ends. The events come from the watch daemon's
PR-state refresher (`gnosis watch start`); without a running daemon, `subscribe` says so.
`gnosis watch status` shows how many subscriptions are active.

## 5. Looking at tasks from the shell

```bash
gnosis agents list                      # every agent in the registry, with live state
gnosis agents show <agent_id>           # one record, its state and waiting messages
gnosis agents stop <agent_id>...        # interrupt, then end the process tree
gnosis agents resume <agent_id> -m "…"  # claude -p --resume, with a message as the first turn
gnosis agents queue list                # requests parked by queue_task
gnosis agents queue start <n>           # take item n off the queue and print its prompt
gnosis agents queue drop <n>
gnosis agents tick                      # reconcile: settle dead runs, wake agents with mail, start held runs
gnosis agents adopt <session_id> --cwd … --after-pid <pid>   # continue another host's mid-turn session headless
```

A parked request is never started for you: the Stop hook reminds you of it, and `queue start` prints the prompt to paste.

**When an editor window closes.** The Air plugin calls `gnosis agents adopt` at shutdown for every
Claude Code chat that is still mid-turn (setting "On window close: keep running", the default; "stop"
hands nothing off). gnosis waits until the window's own agent process is gone, then resumes the same
session in the background and tells it that its in-flight tool call was lost and that it should check
the state of the work before continuing. From then on it is an ordinary headless agent: `gnosis agents
list` shows it, messages reach it, and `stop` / `resume` work. When the machine is at its agent ceiling,
nothing is handed off and the plugin offers to resume the chat when the window reopens.

## 6. Limits

| Limit | Default | Change |
|---|---|---|
| nesting depth: a task at this depth may not start another | 3 (`agents.max_depth`) | `gnosis agents limits --max-depth N` |
| live headless agents on the machine; beyond it `start_task` **queues** and never fails, and the task starts when a slot frees | 16 (`agents.machine_ceiling`, `0` = off) | `gnosis agents limits --ceiling N` |

There is no per-parent cap. `gnosis agents limits` with no flag shows the current values.

| Setting | Default | Change |
|---|---|---|
| the models `start_task` offers (`agents.models`) | any | `gnosis config set-agents-models haiku,sonnet` (`any` to clear) |
| the model a task runs on when none is named (`agents.default_model`) | the `claude` CLI's default | `gnosis config set-agents-default-model haiku` (`clear` to reset) |
| agents may start tasks on their own (`agents.task_autonomy`); the capabilities text says so | off | `gnosis config set-agents-task-autonomy on` |

#### Models per agent CLI

A child runs the same CLI as its parent unless `start_task`'s `agent` names another one (`agent: "claude"` from a Codex session starts a Claude Code task); either way it uses its OWN CLI's model default and list, so each CLI has its own. A child on another CLI does not inherit the parent's permission mode (Claude modes and Codex sandboxes do not translate): it runs with that CLI's default. Name the CLI with `--agent claude|cursor|codex|copilot` (default `claude`):

```bash
gnosis config set-agents-default-model gpt-5 --agent codex
gnosis config set-agents-models claude-sonnet-5.5,claude-haiku-5.5 --agent copilot
gnosis config set-agents-models any --agent cursor      # no limit
gnosis config set-agents-default-model clear --agent codex
```

`gnosis config show` lists the per-CLI keys that are set. A model that is not in that CLI's list is refused, and the error names the CLI. A Claude default is never passed to another CLI. Copilot model ids are dotted (`claude-sonnet-5.5`). The `start_task` tool description names the models and default of the CLI that is calling.

`gnosis config show` lists every `agents.*` value as it resolves now.

gnosis spends no LLM tokens on any of this. Each started or resumed run is listed in gnosis's spend
ledger at zero gnosis cost; the task itself is an ordinary agent session with its own usage.

## 7. What stays plugin-only, and why

- **Plugin chats keep the plugin's own server.** Inside one, the plugin's `air` wins and the gnosis hooks stay silent (`AIR_HOST=plugin`). Both share the registry under `~/.gnosis/agents/`, so a terminal `list_agents` sees plugin tasks and the reverse.
- **No `<air-new-task>` envelope.** Claude Code has no hook on the assistant's text; use the `start_task` tool. The `/new-task` command the agents module writes for Claude Code (`.claude/commands/new-task.md`) asks for exactly that tool call; Cursor, Copilot and Codex terminals have no `/new-task`.
- **Not offered:** `retrieve_trimmed` (a terminal session is never trimmed), `record_finding` and `attach_diagram` (assistant mode is a plugin surface), `record_optimization_fix`, and user drawings on a canvas (`annotate_canvas`): there is no host panel to draw in.
- **Cursor in the Air plugin:** a Cursor chat inside the plugin runs through the plugin's own `air` server; the project registration starts unused and no hooks run there.
- **Copilot in the Air plugin:** the plugin's Copilot chats (`copilot --acp`) keep the plugin's own `air` (over its HTTP bridge). gnosis's Copilot server is named `gnosis-air`, so it never shadows the plugin's `air`; under a `copilot --acp` parent it lists no tools and the hooks stay silent. The chat is offered only the plugin's tools.
- **Codex in the Air plugin:** the plugin's Codex chats (`codex-acp`) keep the plugin's `air`. gnosis registers its Codex server under its own name, `gnosis-air`, because a project `air` would replace the plugin's there. Inside a plugin chat gnosis's server lists no tools and its hooks stay silent.

## Codex

`gnosis instrument` adds the tools to Codex at project scope when Codex is on the machine: a marked block in `.codex/config.toml` (server `gnosis-air`, tools `mcp__gnosis_air__*`), `.codex/hooks.json` and four scripts under `.codex/hooks/`, all git-excluded. A tracked `.codex/config.toml` is never edited (Codex shows as not active).

1. Codex reads a project's `.codex/` only once you trust the folder in Codex (open `codex` there once and accept). Until then `gnosis instrument --status` says "registered, waiting for folder trust in Codex".
2. Codex runs a project hook only after its hash is trusted. The next `gnosis instrument` records that trust for gnosis's own four hooks (never anyone else's). To review them yourself in Codex's `/hooks` instead, run `gnosis config set-agents-codex-hook-trust off`.
3. `gnosis instrument --remove` takes away the block, the hooks, the scripts and the hook-trust entries gnosis wrote. Your own `.codex/` content stays byte for byte.

A task started from Codex runs `codex exec --json` in the parent's sandbox mode; Codex names the session, and gnosis adopts that id. Messages to a finished task resume it (`codex exec resume`).

If a tool answers "this session is not registered", re-run `gnosis instrument .` and start a new session.
