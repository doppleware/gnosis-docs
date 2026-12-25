<!-- Mirrored from the gnosis source repository by scripts/sync_public_docs.py — edit it there. -->

# What changes on your machine: `gnosis instrument` and opening a folder in Air

> **2026-12-09: the agent-facing `air-worktree` tool is retired.** Agents create worktrees with `git worktree add` or their host's own feature; gnosis detects the worktree a session worked in and registers it. The `worktree-groups` module (tool, skill, hooks, CLAUDE.local.md block) no longer installs anything; `--modules worktree-groups --remove` and `--reset` still clean up what it left. The new opt-in module `worktree-isolation` is one hook (`.claude/hooks/gnosis-worktree-isolation.sh`) that denies edits in a main checkout. Since 2026-12-11 it is the `isolation` handler of the hook framework (one `.claude/hooks/gnosis-hook.sh` per project, `.claude/rules/hooks.md`), with the Air plugin's gate rules merged in. The parts of this document describing the old kit are history. See `.claude/rules/instrument.md`.


Two things write into your coding-agent environment: running `gnosis instrument`, and opening
a folder with the Air extension active. This page lists every change either one makes, where
it lands, which agents read it, and why it is there. It is written for the person whose
machine and repository are being instrumented.

Companion pages: [Getting started](getting-started.md) helps you choose between the plugin, the
terminal and both; [install-flow.md](install-flow.md) covers the sign-in and component install, and
`gnosis instrument --help` lists every flag.

## The short version

- **Your git history is never touched.** Every file written into a repository is new,
  gnosis- or Air-owned, and listed in the repository's `.git/info/exclude`. `git status` stays
  clean, and nothing machine-specific can be committed by accident.
- **Agents get one instruction**: look the task up in the knowledge base before grepping. The
  rest of the files teach them how, let it run without permission prompts, and keep the
  knowledge base current.
- **Air adds its worktree workflow**: a tool, a skill and four hooks that tell the agent which
  isolation scope a session runs in. They act only in Air's own chats: a `claude` you start in a
  terminal in the same folder works exactly as before, unless you set the project up for all
  sessions (see "Plugin chats only, or all sessions" below).
- **Opening a folder in Air gives terminal sessions the knowledge part only.** The agent tools for
  terminal sessions (the `agents` module) are installed only when you run `gnosis instrument`
  yourself.
- **Removal is complete and symmetric**, except for two shared items noted at the end.

## 1. Opening a folder in Air

On activation the extension does the following, in this order. Nothing here asks you first,
except the first-run wizard.

### First run only: the component install

The wizard signs you in to JetBrains and runs `gnosis install`. That installs the tools the
agents will call, outside any repository:

| What | Where | Why |
|---|---|---|
| `gnosis` | a `uv` tool from the extension's bundled wheel, on your `PATH` | The knowledge CLI and the analysis pipeline. |
| `jbcontext` | `~/.jbcontext`, shim in `~/.local/bin` | Semantic code search over the repository. |
| `chatter` | `~/.gnosis/bin` | Reads agent transcripts and attributes edited lines to the conversation that wrote them. |
| `embark-call-graph` | a `uv` tool, state in `~/.embark-call-graph` | The call-graph index behind the flow commands and the review's impact analysis. Runs a daemon. |
| your LLM choice | gnosis settings, credentials in `~/.gnosis` or the keychain | The analysis pipeline needs an LLM; this is where its credential lives. |

Air waits for this to finish before instrumenting any repository, because instrumenting earlier
would advertise commands whose backends were not on disk yet.

### Every activation: per-project instrumentation

For every folder in the window, Air runs `gnosis instrument <folder>`. Section 2 lists what that
writes. This is what starts the watcher and keeps the knowledge base current, so it runs
regardless of the "Instrumentation Scope" setting. It refreshes the modules the project already
has and never adds one: the `agents` module (gnosis's own agent tools for terminal sessions) is
never installed by Air, only by `gnosis instrument <folder> --modules agents`, and
`gnosis instrument <folder> --status` lists it as available until you do.

### Every activation: Air's own agent wiring

Written at the "Instrumentation Scope" (default: into the project; "Every project" writes the
same into `~/.claude`).

**The worktree tool.** `~/.air/bin/air-worktree`, a bash script, plus a `jq` binary downloaded
into `~/.air/bin` when none is on your `PATH`. It creates and joins git worktrees so that each
coding task has its own branch and Air can track it. Machine-wide, because hooks and skills
reference it by this path.

**The `air-worktree` skill.** `.claude/skills/air-worktree/SKILL.md`. Documents the tool and the
rule: create a worktree before the first edit of a coding task, work inside it, join an existing
one when asked.

**Four hooks.** Scripts in `.claude/hooks/air-worktree-*.sh`, registered in
`.claude/settings.local.json` (or `~/.claude/settings.json` at user level). Each one first checks
whether it applies to the session (next section) and otherwise exits at once with no output:

| Hook | Runs | Does |
|---|---|---|
| SessionStart | when a session starts, resumes, is cleared or compacted | Hands an Air chat the "Worktrees and isolation scope" rules (the text of `.claude/hooks/air-worktree-rules.md`, written next to the hooks). Silent in a project set up for all sessions, where `CLAUDE.local.md` carries the same text. |
| UserPromptSubmit | every prompt | In a session an Air chat started, tells the agent its isolation scope (worktree, current branch, or agent decides) and lists the worktrees it holds. This is the "Isolation scope for this session" line at the top of each turn. In a session Air did not start, such as Claude Code in a terminal, it says nothing unless that session created a worktree on request. |
| PreToolUse | before a shell command or an edit | Records a pending link when the agent creates, joins or adopts a worktree, so the conversation is linked even if the tool's output is cut short. In a session Air started under worktree isolation, denies an edit to the main checkout until the session has a worktree for that repository. A session Air did not start is never denied and never addressed. Fails open whenever it cannot be sure the rule applies. |
| PostToolUse | after a shell command | Reads the create or join result, records the worktree in the session's state and writes the link the Sessions panel shows. Never blocks. It acts only on a command whose command word is the tool itself; a grep or a commit message that merely mentions "create" no longer triggers it. |

**The "Worktrees and isolation scope" rules**, explaining the three scopes in prose for agents,
including what to do when the session already runs inside a worktree another tool made: register
it with `air-worktree adopt` rather than creating a second one. Air's chats get them from the
SessionStart hook (Claude Code) or with their first prompt (Cursor, Copilot and Codex chats run
no project hooks, so the chat panel adds them, once per session and again after the agent
restarts). Only a project set up for all sessions also carries them as a block in
`CLAUDE.local.md` (marked `<!-- BEGIN AIR worktrees -->`), since every session reads that file.

#### Plugin chats only, or all sessions

Opening a project in Air changes nothing for the sessions you start yourself, apart from the
knowledge base. The worktree hooks decide per session, cheapest test first:

1. `AIR_HOST=plugin` in the environment: Air sets it for every Claude Code chat it runs.
2. The marker `.claude/hooks/air-worktree-all-sessions` next to the hooks: the project is set up
   for all sessions.
3. Air's own record of the session (`~/.air/isolation/<session id>.json`).
4. A walk up the hook's parent processes for the Claude Code ACP adapter Air runs its chats
   through (for an Air build older than `AIR_HOST`), cached per session in `$TMPDIR`. On Windows,
   Git Bash cannot see native parent processes, so this step finds nothing there and steps 1 and
   3 decide.

When none of these holds, the hook exits 0 and prints nothing. The cost per hook call is one
environment check and one file check; a session without `AIR_HOST` adds one read of the hook
payload and, once per session, a few `ps` calls.

To have the worktree workflow in **every** session of a project, terminal sessions included, run
from a terminal:

```bash
gnosis instrument <project> --modules worktree-groups
```

That writes the marker and the `CLAUDE.local.md` block. A session Air did not start then follows
the project's default isolation scope: under "Worktree isolation" its edits to the main checkout
are denied until it creates or joins a worktree. To go back to Air chats only, delete
`.claude/hooks/air-worktree-all-sessions`; the hooks follow at once, and the next kit refresh
moves the block out of `CLAUDE.local.md`. Air's own install never writes or deletes the marker,
so it never changes the mode you chose. Removing the worktree wiring deletes it.

Projects set up before this change are not changed behind your back: the next time Air opens
one, it asks whether to reset it (see "Projects set up by an older version" below). After the
reset the block is gone from `CLAUDE.local.md` (only the text between its markers; the rest of the
file stays) and a terminal session there is no longer addressed.

**Cursor worktrees** (setting "Cursor worktrees" in the Settings tab, `air.worktrees.cursor`,
default auto). Cursor runs its agents in worktrees of its own, under `~/.cursor/worktrees`,
and never runs the hooks above. When Air detects Cursor (the host is Cursor, Cursor already has
worktrees for this repository, or the Cursor CLI is installed) it writes:

| What | Where | Why |
|---|---|---|
| a worktree setup script | `.cursor/worktrees.json` names `.cursor/hooks/air-worktree-setup.sh` | Cursor runs it inside every worktree it creates, and it registers that worktree with Air. Nothing is created; Cursor's checkout stays where Cursor put it. |
| a `sessionStart` hook | `.cursor/hooks.json` and `.cursor/hooks/air-worktree-session-start.sh`, and the same in `~/.cursor/` | When a Cursor session opens inside a worktree of an instrumented repository, the hook registers it and tells the agent it is already in an Air worktree. It also hands the agent the main checkout's `CLAUDE.local.md`: a new worktree holds only committed files, so without this the session would see none of the prompt. |

The copy in `~/.cursor` is the one that reaches sessions inside a Cursor worktree, since the
project copy does not exist there. The hook does nothing in a main checkout or in a repository
Air does not instrument. Air's own Cursor chats (Cursor's `agent acp`) run no hooks, so this hook
only ever runs in Cursor sessions you start yourself: it registers the worktree and gives the
worktree instructions only in a project set up for all sessions, and elsewhere only carries the
main checkout's `CLAUDE.local.md` (the knowledge prompt). A `worktrees.json` or `hooks.json` your team committed, or one you
wrote yourself, is never modified; Air logs the line to add instead. Setting the option to
"Off" removes everything Air wrote here.

**The Code Flows wiring**, only once a call graph exists for the repository: a `code-flows`
skill under `.claude/skills/` and a "Code Flows (call graph)" block in `CLAUDE.local.md`. They
teach two commands: show the flows a line of code takes part in, and search flows by
description. Tracing callers by grep is slow and unreliable; the index is already built.

**An `air` block in `.git/info/exclude`** listing the paths above, so none shows in `git
status`.

### Every activation: the `.gnosis/` folder

Air makes sure `.gnosis/` is ignored in every open repository, through `.git/info/exclude`.
Reviews, diagrams and change models are written there, per branch, often several megabytes.

### State Air keeps in `~/.air`

| Folder | What |
|---|---|
| `bin/` | the worktree tool and a downloaded `jq` |
| `worktrees/<repo>/` | the registry of Air worktrees: metadata, conversation links. Worktrees Cursor made and Air adopted are here too, marked as adopted; removing one from Air only unregisters it |
| `isolation/<session>.json` | the isolation scope each chat chose when its task started |
| `pending-links/` | the hand-off between the PreToolUse hook and the tool |
| `assistant-mode/` | the per-session Assistant Mode flag |

## 2. Running `gnosis instrument`

Run by Air for every open folder, or by you. Default scope is the project; `--user` writes the
equivalent into `~/.claude`, `~/.codex` and `~/.copilot` for every repository.

### Modules

What a run writes depends on the project's **modules**. Each one installs, is recorded per project
and is removed on its own (`--modules X --remove`).

| Module | Writes | Installed by |
|---|---|---|
| `knowledge` | everything from "The knowledge prompt" to "The watcher" below | Air and a bare `gnosis instrument` |
| `search` | no files; whether the knowledge files point agents at semantic code search (jbcontext) and the code is indexed. Off with `--no-search` (Air: Semantic Code Search = None) | Air and a bare `gnosis instrument` |
| `optimizations` | nothing at first; the directions you later apply from an optimization | Air and a bare `gnosis instrument` |
| `shared-kb` | nothing in the project; sharing is configured per machine | Air and a bare `gnosis instrument` |
| `agents` | "The agent tools" below | only you: a bare `gnosis instrument`, or `--modules agents`. Never Air, never an automatic refresh |
| `worktree-groups` | the worktree tool, skill, hooks and rules ("Plugin chats only, or all sessions" above) | only when named: `--modules worktree-groups` |

A bare run you start installs the project's recorded modules plus the defaults (`knowledge`,
`optimizations`, `shared-kb`, `agents`) you have not removed. Air's runs and the watch daemon's
post-upgrade refresh act on the recorded modules only. `gnosis instrument <folder> --status` lists
the modules a project has, the ones available, and the command that adds them.

### Projects set up by an older version

The updated Air plugin treats a project an older Air or gnosis set up like a project that is not set
up yet: the Conversations tab shows the usual "not set up" bar ("This workspace is not currently
instrumented for use with Gnosis. Would you like to set it up?", **Set up**). The question appears
only there, with no notification. Until you press **Set up**, Air changes nothing in the project.

- **Set up** first removes every file and block older versions added (skills, prompts, hooks, the
  worktree rules in `CLAUDE.local.md`, Air's own blocks and its code-flows skill), then sets the
  project up as usual. Afterwards, terminal sessions in the project get the knowledge base only;
  worktree rules and task tools apply in Air chats.
- **Kept:** your knowledge base, conversations, settings, the background watcher, directions you
  applied from an optimization, and what you set up yourself in a terminal (the agent tools, a
  worktree setup for every session). Files git tracks are never touched.
- **Until then** the old files stay, Air does not keep them up to date, and the bar stays.
- **User-level setup** (`air.installScope: user`): there is no question, because that setting is
  already your yes. The update resets your user-level files once.
- **Without Air** (terminal only): `gnosis instrument <folder> --status` says
  "reset available" with the command; `gnosis instrument <folder> --reset` runs it. Nothing runs it
  for you. It is safe to run again if it stopped halfway.

### The knowledge prompt

A short block under a "Codebase knowledge (gnosis)" heading, between
`<!-- BEGIN gnosis-knowledge -->` and `<!-- END gnosis-knowledge -->`.

| File | Read by | Note |
|---|---|---|
| `CLAUDE.local.md` | Claude Code, Cursor | Claude Code's machine-local memory file, loaded next to `CLAUDE.md`. Your own notes outside the markers are kept. |
| `.cursor/rules/gnosis-knowledge.mdc` | Cursor | The same text as an always-applied rule. Cursor reads `CLAUDE.md` before `CLAUDE.local.md`, and in a repository with a long `CLAUDE.md` the prompt sat too deep to be noticed. |
| `.github/copilot-instructions.md` | GitHub Copilot | Copilot's repository instructions, read first. If your repository already commits this file, the prompt goes to `.github/instructions/gnosis-knowledge.instructions.md` instead. |
| `.codex/config.toml` (a marked block holding `developer_instructions`) | Codex | Codex reads it next to your repository's own `AGENTS.md`, once you trust the folder in Codex. When your own `~/.codex/config.toml` sets `developer_instructions`, the project value starts with a copy of your text, because Codex would otherwise replace yours with the project's. The copy stays on this machine (the file is excluded from git) and is rewritten when you change yours. |
| `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.copilot/copilot-instructions.md` | Claude Code, Codex, Copilot | `--user` only. |

**What it says.** Before any grep, read, edit or subagent, run one knowledge lookup phrased as
the task. Then: what to do inside an Air worktree, how to delegate to the explorer subagent,
and the commands available on this machine.

**Why.** Models do not reach for a knowledge base on their own. In headless sessions, a prompt
that said "prefer gnosis over grep" produced a lookup in 5 of 32 runs; one that made the lookup
a concrete first step produced 32 of 32. The wording is tested before every change and carries
a version stamp.

**Why it spells a full path.** An IDE launched from the macOS Dock has no `~/.local/bin` on its
`PATH`, so a bare `gnosis` failed there. The full path is also why the file must stay local.

**Why the command list varies.** Code search needs `jbcontext` and the flow commands need
`embark-call-graph`. A command whose backend is missing is left out. Re-run instrument after
installing one.

### Skills

Markdown files under `.claude/skills/<name>/SKILL.md`, read by Claude Code, Cursor and the
Copilot CLI. The front-matter description says when a skill applies; the body is loaded only
when it is used, so skills cost nothing until then.

| Skill | Teaches | Why |
|---|---|---|
| `gnosis-knowledge` | The `gnosis knowledge` commands and how to follow the ready-to-run links in their results. | The prompt says "look it up"; this is how. |
| `gnosis-search` | Searching earlier conversations' topics and decisions in this project. | Project scope only; it bakes the project path in. |
| `gnosis-research` | Exploring unfamiliar code: semantic search plus the recorded history of what is found. | "How does X work" before a change. |
| `gnosis-review` | Reviewing a change with each changed file's history. | Reviewing a branch, judging blast radius. |
| `gnosis-org-search`, `gnosis-dependency-search`, `gnosis-blast-radius` | Searching across many repositories. | Experimental; installed only when `jbcontext` is present, since they delegate to it. |

At user level the skills are also copied into `~/.copilot/skills`, the only place the Copilot
CLI reads personal skills from.

### The gnosis-explorer subagent

`.claude/agents/gnosis-explorer.md`: a subagent limited to running commands and reading files.
It runs the knowledge lookups in its own context and returns a short report with file
locations, decisions, prior tasks and citations, which keeps the JSON out of the main
conversation. Copilot gets a second copy at `.github/agents/gnosis-explorer.agent.md` without
the model pin, because it read the pinned model name literally and failed on every first spawn.

### The `/new-task` command

`.claude/commands/new-task.md`, written only with the agent tools (the `agents` module) and only
for Claude Code. Typing `/new-task <what to do>` in a terminal session makes the agent start a new
tracked task with the `start_task` tool, handing it the files, line numbers and findings the next
agent needs. A knowledge-only setup (what the Air plugin installs) writes no command: in the
plugin's own chats `/new-task` works without a file, because the plugin expands it itself.

### The agent tools (`agents` module)

Lets a terminal session start tasks, message them, queue requests and stop or resume them, with the
same tools the Air plugin's chats have. All of it is project scope, git-excluded, and registered
only for the agent CLIs present on the machine:

| CLI | Writes |
|---|---|
| Claude Code | the `air` tool server in Claude Code's local scope for this project (`~/.claude.json`, nothing in the repository), four hook scripts in `.claude/hooks/air-agents-*.sh` registered in `.claude/settings.local.json`, and `/new-task` |
| Cursor | `.cursor/mcp.json`, `.cursor/hooks.json` with `.cursor/hooks/air-agents-*`, and `.cursor/cli.json` |
| GitHub Copilot CLI | `.github/mcp.json` (server `gnosis-air`), hooks in `.github/copilot/settings.local.json` and `.github/copilot/hooks/`, and `.github/instructions/gnosis-agents.instructions.md` |
| Codex | a marked block in `.codex/config.toml` (server `gnosis-air`), `.codex/hooks.json` and `.codex/hooks/` |

Copilot and Codex read these only once you trust the folder in that CLI. A config file your
repository commits is never edited; that CLI is reported "not active". In the Air plugin's own
chats the plugin's tools win and these stay silent. How to use them:
[Agent tools in a terminal session](agent-tools-in-the-terminal.md).

### Settings entries

Into `.claude/settings.local.json` in the project, or `~/.claude/settings.json` with `--user`.
Only gnosis's own entries are touched.

| Entry | Why |
|---|---|
| `permissions.allow`: `Bash(gnosis knowledge:*)` and the full-path form | Otherwise Claude Code asks you to approve the lookup the prompt just told the agent to run, every time. |
| `sandbox.excludedCommands`: `gnosis`, `jbcontext`, `embark-call-graph` | Claude Code's Bash sandbox blocks the socket `jbcontext` authenticates through, which turned every code search into a silent failure. Inert until you turn the sandbox on. |
| `--hooks` / `--hooks-mode warn\|deny` only: three `air-gnosis-*.sh` hook registrations | See "Knowledge gates" below. |

### The trust flag

The project is marked trusted in `~/.claude.json`. Headless runs of Claude Code never show the
trust dialog, and an untrusted project ignores `settings.local.json`, which would disable
everything above. This is the one write outside the repository that `--remove` leaves in place.

### Knowledge gates (`warn` by default from Air, off from the bare CLI)

`gnosis instrument --hooks-mode warn|deny` (`--hooks` = `warn`) adds three scripts that remind
the agent of the knowledge base on every prompt and track two gates: a **discovery gate** (one
semantic code search — `gnosis knowledge search-code`, `jbcontext search` — plus a read before
grep/find/`git log`; the decision lookup `gnosis knowledge search` does not count, it is run by
every task anyway) and an **edit gate** (one real `gnosis knowledge` lookup before the first edit
of existing code). In `warn` mode nothing is ever blocked: the first gated call of a prompt is
allowed and carries a one-line tip the agent reads; in `deny` mode the call is refused with that
tip as the reason, capped per prompt so the agent is never trapped. The Air setting
`air.gnosisHooks.mode` passes the mode (default `warn`; `off` removes the hooks).

The gates are **local to the repository you instrumented**: they live only in that repo's
`.claude/settings.local.json` (never in `~/.claude`, whatever Air's install scope), and the
scripts fail open for anything outside it — a session whose cwd is another repository, a
`cd` elsewhere, a path argument outside. A linked git worktree of the instrumented repository
counts as inside, because the code index covers it. The mode is recorded per project and
replayed by every later bare run; with the gates on, the knowledge skill gains a paragraph
describing them and their mode.

### A warning when the team starts tracking one of these files

If a teammate commits a path Air wrote locally, such as `.github/copilot-instructions.md` or
`.cursor/hooks.json`, your next pull would stop with "untracked working tree files would be
overwritten". Instrument checks the upstream branch and prints the file and the two steps that
resolve it before that happens.

### The `gnosis` block in `.git/info/exclude`

Every path above, plus `.gnosis/`, in one marked block. Rewritten in place on every run; the
rest of the file is yours.

### The watcher

Project scope starts a `gnosis watch` daemon for the repository. It ingests, classifies and
analyzes conversations as they land on disk, which is what fills the knowledge base. Its pidfile
and log are under `~/.gnosis/watch/`; the store itself is at `~/.local/share/gnosis/`. It also
registers the repository with the call-graph daemon when one is installed. `--user` starts
nothing.

### Legacy cleanup

Earlier builds wrote the prompt into the committed `CLAUDE.md` or `AGENTS.md`. Instrument now
removes that block when doing so restores the file to what is committed. A block your team
committed is left alone, with a note to remove it in a commit of your own.

## 3. Only when you use a feature

These are not part of activation or instrumentation, but they do write into the repository:

- **Reviews, diagrams and change models** go under `.gnosis/` (ignored, see above).
- **"Walk in editor"** can export a CodeTour file into `.tours/` when you ask it to.

## 4. Removing it

| Command | Undoes |
|---|---|
| `gnosis instrument --remove` | the project-level files, the settings entries, the watcher, and every module the project has |
| `gnosis instrument <project> --modules agents --remove` | only the agent tools; later bare runs leave them off until you name `--modules agents` again |
| `gnosis instrument --user --remove` | the user-level files, including the legacy `~/.claude/settings.local.json` older builds wrote |
| Air: "Remove all agent instrumentation" | both of the above (except the agent tools you installed yourself) plus the worktree and code-flows wiring at both scopes (the hooks, the rules file and the all-sessions marker included), and the Cursor files in each project and in `~/.cursor` |
| `gnosis instrument <project> --modules worktree-groups --remove` | the worktree wiring gnosis installed: skill, hooks, rules file, all-sessions marker, registrations and the `CLAUDE.local.md` block |
| Air: "Remove gnosis components" | the installed tools and credentials; data stays |
| Air: "Delete local data" | the conversation store and caches |

Kept on purpose: the call-graph registration, because it is shared by every tool on the
machine; the `.gnosis/` exclude entry, because reviews already on disk live there; the trust
flag in `~/.claude.json`; and existing Air worktrees, which stay usable.
