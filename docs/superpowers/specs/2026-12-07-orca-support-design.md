# Orca support — design

Date: 2026-12-07 · Probed against Orca 1.4.294 (`orca` CLI), codex-cli 0.174.0

## Intent

Everything planter does in herdr and the Herdr app must also work inside Orca
(the desktop app whose CLI is `orca`): delegating a task to another pane
(tenant and its three runners), opening a work's own worktree with
planner/worker/reviewer panes (workshop), driving an issue to a PR from the
planner pane (collab), and tearing the work down (sweep).

## Goals

- Each of the seven skills gains an **Orca** section, in the same style as the
  existing **Herdr app** sections: same flow, Orca's commands.
- The user still sees three panes in one tab: `planner` down the left,
  `reviewer` top right, `worker` below it.
- Every herdr capability has a row in the parity table below. A gap is written
  into the skill as a STOP or a stated limitation, never dropped silently.

## Non-goals

- Changing the tmux, cmux, herdr, or Herdr app paths.
- Orca features with no herdr counterpart: task DAGs, decision gates, paired
  servers and `--on`, chats (`--surface chat`), bots, the embedded browser,
  linking issues to the workspace card.
- Driving Orca from outside an Orca terminal.

## Anti-goals

- Typing a task into another agent's input with `orca terminal send`. Orca's
  own rules forbid it; agent work goes through orchestration.
- Polling the mailbox in a loop, or a watcher script running a consuming
  `orchestration check` — that takes the mail the planner needs.
- `orca orchestration reset`, `orca terminal close --worktree … --all`, or
  `orca worktree rm --force`.

## Approaches

1. **Mirror herdr with `terminal send`.** Works end to end in probes
   (multi-line paste, `turn_started` proof, `tui-idle` wait, transcript read),
   but it is the path Orca's guide forbids for agent-to-agent messages.
2. **Plain Orca mail** (`orchestration send --to <terminal>`). Rejected by
   probe: the receiving agent ran `check`, read the mail, and did not act on it.
3. **Orca orchestration** — chosen by the user. Agent work is handed over as an
   Orca Task with `orchestration worker-start`, the worker reports with
   `worker_done`, and Orca wakes the planner.

Within 3, workers are started **into the visible panes** with
`worker-start --terminal <handle>` rather than `--agent` (which opens a tab or
chat and closes it when the worker finishes). Probed: the task ran in the
titled split pane, the pane stayed open afterwards (`terminalState: retained`),
and a follow-up sent to the settled Dispatch ran in the same pane. This keeps
the three-pane flow, so workshop still lays out and starts all three agents.

## Constraints found by probing

| # | Finding | Consequence |
|---|---|---|
| 1 | Every Orca terminal, bare shell or agent, has `ORCA_TERMINAL_HANDLE`, `ORCA_WORKTREE_ID`, `ORCA_PANE_KEY` (`<tabId>:<leafId>`). | Detection and own-pane lookup. |
| 2 | `--worktree current` resolves from the shell's cwd, not from the terminal. | Always pass `--worktree "id:$ORCA_WORKTREE_ID"`. |
| 3 | `terminal split` returns `.result.split.handle` and leaves focus on the caller. `--direction vertical` = left/right, `horizontal` = top/bottom. | No focus dance as in the Herdr app. |
| 4 | `terminal set-pane-title` sets `terminals[].paneTitle`, which survives the agent repainting `title`. | Roles and tenant names are found by `paneTitle`, never by `title`. |
| 5 | `claude` or `codex` started in a pane (`terminal split --command`, or typed into its shell) is recognized: `agentIdentity` is set and `worktree ps` lists it with a state. `agentIdentity` can lag a few seconds behind `tui-idle`. | An agent in a split is a real Orca agent. |
| 6 | `worker-start --spec-file <f> --terminal <h>` returns `dispatchId`, `taskId`, `runId`; creates a Run bound to the caller when none is bound. The pane receives the spec under Orca's worker preamble. | The hand-off primitive. |
| 7 | A claude worker ends with `worker_done`. So did a codex worker on a review-shaped task. A codex worker told only to reply with one word answered and stopped without it; Orca then mailed the coordinator an `escalation` with `stopReason: finished`. | Both mean "the turn ended — read the worker". |
| 8 | On either mail Orca types into the coordinator's input: `You have 1 orchestration message. Run orca orchestration check --run <run> --terminal <handle>`. A coordinator already blocked in `check --wait` gets the mail as that call's result instead. | The wake-up needs no report instruction in the prompt. |
| 9 | `send --to dispatch:<id>` to a settled worker starts a follow-up Task in the same pane and returns a **new** `dispatchId`. | Rework rounds. |
| 10 | `worker-read --dispatch <id>` returns the worker's transcript; `worker-show` gives `state`, `stage`, `activity`, and `observation.agentWait` when a human must answer a prompt. | Reading results, spotting a blocked pane. |
| 11 | Closing a pane that holds an unsettled Dispatch mails the coordinator `escalation: Worker exited without reporting`. | Expected noise in sweep; say so. |
| 12 | A bare `codex sandbox -- orca status` fails with `EPERM`, but codex running in an Orca pane ran `orca orchestration send` and `check` successfully. | No special case for codex panes: either ending in finding 7 is normal. |
| 13 | `worktree create --name <n> --branch <b> --base-branch <base>` (`<base>` = `origin/main` etc., as workshop Step 2 resolves it) uses `<b>` verbatim, sets no upstream, lands in `~/orca/workspaces/<repo>/<n flattened>`, and opens one shell terminal. | Checkout path is read from the reply, not predicted. |
| 14 | `--branch` naming a local branch that is not checked out: that branch is checked out as it is. Naming one already checked out in a worktree: Orca silently makes `<b>-2`. | workshop must look in `git worktree list --porcelain` first and never call create for a checked-out branch. |
| 15 | `orca worktree rm` without `--force` refuses untracked or modified files, as git does. | Same guard as today. |
| 16 | After a plain `git worktree remove`, Orca drops the workspace by itself and disconnects its terminals — but a command chain already running in such a terminal finishes first. | sweep writes its record before removing, and removes in one chained command as its last action. No separate "close workspace" call exists or is needed. |
| 17 | `terminal read` (stream) shows a shell's echoed sentinel on a line of its own; there is no blocking wait on output. | tenant-shell polls with a cursor. |
| 18 | `terminal wait --for tui-idle` returns once the agent's TUI is ready for input; a first-run trust dialog also satisfies it. | Confirm with `agentIdentity` and a screen read before handing work over. |

| 19 | After a `finished` escalation the Dispatch stays **open** (`state: ready`). `send --to dispatch:<id>` to it is delivered and acted on in the same pane under the **same** id, and the next turn end sends another `finished` escalation. A second `worker-start --terminal` on that pane is refused with `terminal_busy`, and the error names the open Dispatch id. | One rule for both kinds: always `send --to dispatch:<latest id>`, and adopt the `dispatchId` in the reply when it carries one. `terminal_busy` recovers a lost id. |
| 20 | A worker stopped on a permission prompt mails the coordinator `escalation: Worker is waiting for permission`; its `worktree ps` state is `waiting`. | A blocked pane wakes the planner too. |
| 21 | An agent that was never prompted, or sits at its prompt after a turn, reads `done` in `worktree ps`. | `done` is the only state that is safe to act around. |
| 22 | `worker_done` is sent from inside the worker's turn. | Wait for `tui-idle` before reading the transcript. |
| 23 | On a just-created workspace, `terminal set-pane-title` on its lone terminal returned `ok: false`; the same call succeeded after the first split. | workshop titles the planner after the reviewer split and checks `ok`. |
| 24 | The sweep chain run from a claude pane's own shell tool also ran to the end (checkout, branch, and workspace gone); the coordinator of that pane's task then got `escalation: Worker lost without reporting` (`stopReason: lost`). | Finding 16 holds for an agent planner, not only a shell. |
| 25 | Mail carries `payload.dispatchId` and, on escalations, `payload.stopReason` (`finished`, `exited`, `lost`); subjects seen: `Worker stopped without reporting` (finished), `Worker exited without reporting`, `Worker lost without reporting`, `Worker is waiting for permission`. `worker-start` replies `state: ready` once the pane took the task. | The skills branch on `stopReason` and match mail to a pane by `dispatchId`. |

## Rules that follow

- **Safe state.** Before a rebase, a pane close, or a removal: every pane is
  either a shell prompt with no `agents[]` row, or an agent whose state is
  `done`. `working`, `blocked`, `waiting`, or no state at all: STOP and report.
- **Reading a result.** On a wake: run the `check` the note names, then
  `terminal wait --terminal <h> --for tui-idle --timeout-ms 600000`, then
  `worker-read`. `worker_done`, or `escalation` with `stopReason: finished`:
  the turn ended. `Worker is waiting for permission`, or any other escalation:
  read the screen and report it; never answer it.
- **A worker's question.** Mail of type `question` (the worker used `ask`) is
  reported to the user when the answer does not follow from the task, then
  answered with `orchestration reply --id <message_id> --body-file <f>`.
  tenant's foreground wait therefore passes no `--types` filter.
- **Which Dispatch.** First hand-off to a pane: `worker-start --terminal`.
  Refused with `terminal_busy`: take the Dispatch id from the error and send to
  it. Every later hand-off: `send --to dispatch:<latest id>`. This also covers a
  pane whose id was lost or whose agent was restarted. Never `worker-stop` to
  get past it.
- **No mail, no wake.** A pane that stalls without Orca noticing is not detected. Stated as a limitation in tenant-claude and collab; after a `finished` turn the screen is read for a background command still running.
- **Main checkout.** workshop never reuses the main checkout as the work's place: STOP.
- **View.** `worktree create` does not switch the user's view (documented by
  Orca; `--activate` only when the user asked to jump there).

## Parity table

| herdr | Orca | Gap |
|---|---|---|
| `$HERDR_ENV` = 1 | `$ORCA_TERMINAL_HANDLE` set and `orca status --json` → `.result.runtime.reachable` true | — |
| `$HERDR_PANE_ID`, `$HERDR_WORKSPACE_ID` | `$ORCA_TERMINAL_HANDLE`, `$ORCA_WORKTREE_ID` | — |
| `pane list --workspace` + `.label` | `terminal list --worktree "id:$ORCA_WORKTREE_ID" --json` + `.paneTitle` | — |
| `pane layout` (wide or tall) | `tput cols`/`tput lines` in the caller's own shell call; no size in the CLI | default `vertical` (right) when it cannot be read |
| `pane split --no-focus` + `pane rename` | `terminal split --terminal <h> --direction …` + `terminal set-pane-title` | — |
| `pane read` | `terminal read --terminal <h> --screen` (what is shown) or stream with `--cursor` (history) | — |
| `pane get` `.agent`, `.agent_status` | `terminal show` `.agentIdentity`; state from `worktree ps --json` `agents[]` joined on `paneKey` = `<tabId>:<leafId>` (`working`, `blocked`, `waiting`, `done`) | — |
| `pane run` | `terminal send --terminal <h> --text '<cmd>' --enter` (shells only) | — |
| `pane wait-output --regex` | poll `terminal read --cursor` for the whole-line sentinel | polling, not blocking |
| `agent start --kind --pane -- flags` | `terminal split --command '<env><agent> <flags>'`, or `terminal send` into an existing shell prompt; then `terminal wait --for tui-idle --timeout-ms 60000` and confirm `agentIdentity` | no agent name; the pane title is the name |
| `agent prompt --wait` | `orchestration worker-start --environment local --spec-file <f> --task-title <t> --terminal <h> --json` | prompt is wrapped in Orca's worker preamble |
| later prompts to the same agent | `orchestration send --environment local --to dispatch:<latest id> --subject <s> --body-file <f> --json` | track the newest `dispatchId` per pane (finding 19) |
| `agent wait` | end the turn; Orca wakes the planner. Foreground alternative for tenant: `orchestration check --environment local --wait --timeout-ms 600000` | — |
| `agent read` | `orchestration worker-read --dispatch <id> --json` | — |
| `blocked` | Orca mails the coordinator an escalation (finding 20); `worktree ps` state `blocked`/`waiting` | — |
| pane reports with `agent prompt <planner>` | built in: `worker_done`, or the `finished` escalation | either ending is normal (finding 7) |
| `worktree create --branch --base --label` | `worktree create --name <flattened branch> --branch <b> --base-branch <base> --no-parent --json`, then `worktree set --worktree id:<id> --display-name "<label>"` | path differs from `~/.herdr/worktrees` |
| `worktree open` (reuse) | workspace of the existing checkout: `worktree show --worktree path:<checkout> --json` | not an Orca workspace → STOP and report |
| `pane close` | `terminal close --terminal <h>` | — |
| `workspace close` | happens when the checkout is removed (finding 16) | cannot keep the workspace after removing the checkout |

## Design per skill

### tenant

- Step 1 table gains the Orca row; the inside-only rule and the "two set, ask"
  rule extend to it. `TERM_PROGRAM=Orca` alone is not the check.
- Step 2 Orca: exists → `paneTitle` = `<name>` in the caller's own worktree.
  Create → split the caller's own terminal, title the new pane `<name>`. No
  new worktree or tab unless the user asked.
- Step 3 Orca: `terminal read --screen`; `agentIdentity` says whether an agent
  occupies it.
- Monitoring contract Orca paragraph: agents report through orchestration (no
  capture comparison); shell uses the sentinel poll. Sandbox note covers `orca`.
- Common Mistakes: `--worktree current` from another cwd; matching on `title`.

### tenant-claude / tenant-codex

- Launch or reuse: `agentIdentity` = `claude`/`codex` → reuse. Otherwise start
  it in a new split with `--command`, or `terminal send` into a shell the user
  already has at a prompt. Wait `tui-idle`, confirm `agentIdentity` (retry the
  read for a few seconds), read the screen; a dialog is reported, not answered.
- Hand over with `worker-start … --terminal <h>`; the spec is written to a file
  in the scratch directory and passed with `--spec-file`.
- Wait: foreground `check --wait` with a 10-minute timeout (timeout = interim
  report, wait again), then as **Reading a result** says. A response that ends
  in a question is reported as a question.
- Fire-and-forget: `worker-start`, confirm `state: ready`, stop.
- codex: plain `codex <flags>`; its turn ends with `worker_done` or the
  `finished` escalation, both normal.

### tenant-shell

- Sentinel `<command>; echo "PLANTER_END_""<id>=$?"` (the Herdr app form), sent
  with `terminal send --text … --enter`. Take `nextCursor` from a read before
  sending; poll `terminal read --cursor` every 15–30 s for a whole line
  `PLANTER_END_<id>=<code>`.

### workshop

- Step 0 admits Orca. Steps 1, 2, 6 unchanged.
- Step 3 Orca: fetch; if `git worktree list --porcelain` shows the branch
  checked out → reuse that path and its Orca workspace; else `worktree create`
  (finding 13), then `--display-name`. Read `.result.worktree.id` and `.path`.
- Step 4 Orca: the workspace's first terminal is the planner; split it
  `vertical` → reviewer, split the reviewer `horizontal` → worker; title all
  three. Reuse path: list first, add only what is missing. Rebase checks use
  the **Safe state** rule in place of `pane get`.
- Step 5 Orca: reviewer and worker start through `--command`
  (`<env><agent command>; exec "$SHELL" -l`); the planner is typed into the
  first terminal once its prompt shows. `<env>` as in the Herdr app section.
  Codex runs as plain `codex -m … -c model_reasoning_effort=…`.

### collab

- Step 0 Orca: targets are the `worker`/`reviewer` `paneTitle` rows of
  `terminal list --worktree "id:$ORCA_WORKTREE_ID"`.
- "Hearing back" Orca: no report instruction in the prompt. First hand-off to a
  pane is `worker-start --terminal`; every later one to that pane is
  `send --to dispatch:<its latest id>` (**Which Dispatch**). Then end the turn.
  On the wake note, follow **Reading a result**. Dispatch ids per pane are
  recorded in the plan file so they survive a compaction.
- An Orca table like the Herdr app one maps each command.
- Recovery: the codex-daemon item is marked herdr-only.

### sweep

- Step 2/7 pane checks use the **Safe state** rule plus a screen read.
- Step 7 Orca: close worker and reviewer with `terminal close --terminal`;
  write the result to the plan file **before** removing anything; then, as the
  last action, one command: `cd <main> && rm -rf -- <approved> && git worktree
  remove <checkout> && git branch -D <branch>`. The workspace closes with it.
  When anything is kept for the user, stop before this command and report.

### Everything else

- `README.md`, `README.ko.md`: Orca named beside herdr; skills table updated.
- `plugin.json` ×2 → `0.18.0`; `marketplace.json` ×2 descriptions.
- Frontmatter `description` of each skill names Orca.

## Left to the builder

- Exact wording, and where each Orca paragraph sits in its file.
- Verifying while writing: that `<env>` prefixes before `claude`/`codex` in
  `--command` keep Orca's agent recognition; the planner-start timing in a
  fresh workspace; the tenant `check --wait` flow from a caller that has no
  Run yet.
