---
name: tenant-claude
description: Use when a task delegated to a tmux/cmux/herdr/Herdr app/Orca session, window, pane, or surface should run under the claude CLI — "run this with claude in a new split", "새 창에서 claude로 시켜줘", "다른 claude에게 맡겨줘" — the default planter runner when the user names no other tool
---

# Running claude in a Delegated Session

## Overview

Launch or reuse a `claude` instance in the target session, inject the task prompt, then watch the screen for completion.

**REQUIRED BACKGROUND:** planter:tenant defines target resolution and the monitoring contract.

## Step 1: Launch or reuse

Capture the target screen. If claude is already running (input box, or "esc to interrupt"), reuse it. Otherwise:

- tmux: `tmux send-keys -t <target> 'claude' Enter`
- cmux: `cmux send --surface <ref> 'claude'` then `cmux send-key --surface <ref> enter`

Re-capture every 2–3 s (up to ~30 s; this faster poll applies to startup only — steady-state monitoring follows the planter:tenant contract) until the input box renders. If it never does, report the captured screen verbatim.

A trust/permission dialog may render first ("Do you trust the files in this folder?"). Do NOT answer dialogs yourself unless the user authorized it — report what the dialog says.

## Step 2: Inject the prompt

Single-line prompt — literal payload, Enter as a separate event:
- tmux: `tmux send-keys -t <target> -l '<prompt>'` then `tmux send-keys -t <target> Enter`
- cmux: `cmux send --surface <ref> '<prompt>'` then `cmux send-key --surface <ref> enter`

Multi-line prompt — use bracketed paste, never per-line Enter (each Enter would submit early):
- tmux: `printf '%s' "$PROMPT" | tmux load-buffer - && tmux paste-buffer -p -t <target>` then Enter
- cmux: `cmux set-buffer "$PROMPT"` then `cmux paste-buffer --surface <ref>` then enter

Use the buffer method for cmux whenever the prompt contains `\n`/`\r`/`\t` character sequences — `cmux send` interprets those as Enter/Tab keys.

Re-capture to confirm the text sits in the input box BEFORE sending Enter.

## Step 3: Completion and report

Working: spinner / "esc to interrupt" visible. Done: working indicators gone, input box idle — confirm with two identical captures per the monitoring contract. An idle input box is not proof of completion on its own — claude may be asking a follow-up question, which also yields identical captures. Read the captured content: if it ends in a question or a request for input, report that to the user instead of declaring the task done. Report the final response from scrollback (`tmux capture-pane -p -J -S -200 -t <target>`).

If the screen shows a permission request from the delegated claude, report it to the user instead of pressing keys on it.

## herdr

herdr recognizes the agent and reports its state, so Steps 1–3 collapse into agent commands — no startup polling, no capture comparison.

1. **Launch or reuse.** If `herdr pane get <pane_id>` shows `.agent` = `claude`, reuse it (target: its `.name` from `herdr agent list`, or the pane id). Otherwise the pane must be at a shell prompt:
   `herdr agent start <name> --kind claude --pane <pane_id>` — name matches `[a-z][a-z0-9_-]{0,31}`; user flags go after `--`. It returns once claude is ready for input. On `timeout`, read the pane (`herdr pane read <pane_id> --source recent-unwrapped --lines 50`) — usually a trust/permission dialog — and report it; do not answer it.
2. **Inject and wait.** `herdr agent prompt <name> '<prompt>' --wait --timeout 600000`. Multi-line prompts go in as-is — herdr submits via bracketed paste, so no buffer workaround.
3. **Branch on `.result.agent.agent_status`:**
   - `blocked` — a permission request or question dialog. Read it and report; do not send keys.
   - `idle` / `done` — read the result: `herdr agent read <name> --source recent-unwrapped --lines 200`. A follow-up question also settles as `idle`; if the response ends in a question, report it instead of declaring done.
   - error `agent_prompt_stalled` (no state change within 5 s) or `timeout` — read the pane and report interim status.

## Herdr app

`hc` also recognizes the agent and reports its state, so the same collapse applies.

1. **Launch or reuse.** If `hc get <t> --json` shows `.status.app` = `claude-code`, reuse it. Otherwise launch it in a new split (Create in planter:tenant Step 2), passing the program as `argv` through a login shell so `PATH` and the user's shell setup load — a bare program name fails with `spawn_failed`, and `sh -c` misses `PATH` too:
   `"argv": ["<$SHELL>", "-lic", "<env>claude <flags>; exec \"$SHELL\" -l"]` — build the whole `terminal.open` JSON with a JSON encoder, not by hand.
   `<env>` is `CLAUDE_CONFIG_DIR=<value> ` when your own environment sets it (a new terminal does not inherit yours; quote the value with `printf %q`). `exec "$SHELL" -l` leaves a shell behind when claude exits, as a herdr pane does. Then `hc wait <t> --timeout 60` — it returns `idle` once claude is ready for input; confirm with `hc get <t> --json` that `.status.app` is `claude-code`, since a shell that has not started claude yet carries no app. A terminal the user already has at a shell prompt: `hc send <t> '<env>claude <flags>'`, then the same wait — but never type into a shell that was just opened: its startup files may still be loading, and the Enter then lands on claude's trust dialog and picks "No, exit". If the wait ends on anything but `idle`, read the screen (`hc read <t> --lines 50`) — usually a trust/permission dialog — and report it; do not answer it.
2. **Inject and wait.** `hc send --wait --timeout 600 --json <t> '<prompt>'`. Multi-line prompts go in as one paste, so no buffer workaround. The agent sees the prompt wrapped as `<hc from="<your id>">…</hc>`.
3. **Branch on `.wait.status`:**
   - `blocked` — a permission request or question dialog. Read it and report; do not send keys, and do not retry with `--force`.
   - `idle` / `done` — read the result: `hc read <t> --lines 200`. A follow-up question also settles; if the response ends in a question, report it instead of declaring done.
   - `.started` is `false` — the prompt did not land; read the screen before sending again (it may still have arrived). `.wait.reason` = `timeout` — read the pane, report interim status, then `hc wait <t> --timeout 600`. A wait on a terminal that is already idle or done returns at once, so waiting again cannot miss a turn that ended in between.

## Orca

Orca recognizes the agent too, and a task reaches it as an Orca Task instead of typed input — so no startup polling and no capture comparison, and Orca tells you when the turn ends. Never type the task into the pane with `orca terminal send`; Orca reserves that for shells. Pass `--json` on every call.

1. **Launch or reuse.** If `orca terminal show --terminal <handle> --json` shows `.result.terminal.agentIdentity` = `claude`, reuse it. Otherwise launch it in a new split (Create in planter:tenant Step 2) by adding the program as `--command`:
   `--command '<env>claude <flags>; exec "$SHELL" -l'`
   `<env>` is `CLAUDE_CONFIG_DIR=<value> ` when your own environment sets it (quote the value with `printf %q`); `exec "$SHELL" -l` leaves a shell behind when claude exits. A pane the user already has at a shell prompt: `orca terminal send --terminal <handle> --text '<env>claude <flags>' --enter --json` — starting a program at a shell prompt is what that command is for. Then `orca terminal wait --terminal <handle> --for tui-idle --timeout-ms 60000 --json`, and confirm `.agentIdentity` is `claude` (it can trail the wait by a few seconds — read it again for up to 10 s). The wait is also satisfied by a trust or permission dialog, so read the screen (`orca terminal read --terminal <handle> --screen --json`) before going on; a dialog is reported, not answered.
2. **Hand over.** Write the prompt to a file in the scratch directory — multi-line text never goes on the command line — then:
   `orca orchestration worker-start --environment local --spec-file <file> --task-title "<a few words>" --terminal <handle> --json`
   Keep `.result.dispatchId` (`ctx_…`); `.result.state` = `ready` means the pane took the task. Orca wraps the prompt in its own worker preamble, which tells the agent how to report back — add no report instruction of your own. Error `terminal_busy`: an earlier task is still open on that pane, and the error names its Dispatch id. Send to that instead: `orca orchestration send --environment local --to dispatch:<id> --subject "<a few words>" --body-file <file> --json`. Never run `orchestration worker-stop` to free the pane. A later prompt to the same pane also goes through that `send`; when its reply carries a `dispatchId`, that is the id to use from then on.
3. **Wait and read.** `orca orchestration check --environment local --wait --timeout-ms 600000 --json` blocks until mail arrives (keepalive lines go to stderr). The mail is for every task you have out, so match each message's `payload.dispatchId` to the id you hold — mail for another Dispatch belongs to that hand-off. Branch on the message `type`:
   - `worker_done`, or `escalation` whose `payload.stopReason` is `finished` (the agent ended its turn without reporting — the same thing for your purposes): the report is sent from inside the turn, so first `orca terminal wait --terminal <handle> --for tui-idle --timeout-ms 600000 --json` and check `orca orchestration worker-show --dispatch <dispatchId> --json` gives `.result.activity` = `idle` (not yet: wait again), read the screen — if it says work is still going (Claude shows `N shell still running` after pushing a long command to the background), wait for `tui-idle` again once that has finished — then read the result: `orca orchestration worker-read --dispatch <dispatchId> --json`. A follow-up question also ends a turn; if the response ends in a question, report it instead of declaring done.
   - `escalation` `Worker is waiting for permission`: a permission request or question dialog. Read the screen and report; do not send keys.
   - `escalation` with `payload.stopReason` = `exited` or `lost` (`Worker exited without reporting`, `Worker lost without reporting`): the agent in the pane is gone, or Orca can no longer tell. Read the screen and `orca orchestration worker-show --dispatch <id> --json`, and report what they show; do not start a second agent or resend on your own.
   - Any other `escalation`: read the screen and report it.
   - `question`: the agent asked you through Orca. Answer it yourself only when the answer follows from the task; otherwise ask the user. Reply with `orca orchestration reply --id <message id> --body-file <file> --json`, then wait again.
   - The wait times out: read the pane, report interim status, then run the same wait again. Do not loop on `check` without `--wait`.

   If Orca types `You have 1 orchestration message. Run orca orchestration check …` into your own input instead, that is the same mail arriving while you were not waiting: run the command it names and branch the same way.

Fire-and-forget: stop after item 2 once `.result.state` is `ready`.

Orca only wakes you on mail. A pane that stalls without any — a dialog Orca does not recognize — is not detected; the user sees it in the pane, and a wait that times out is the moment to read the screen.

## Common Mistakes

- Sending the prompt before the input box renders — keystrokes land in the shell.
- Multi-line prompts via repeated send-keys + Enter — submits the first line alone.
- Auto-answering trust/permission dialogs without user authorization.
- Orca: typing the task into the agent's pane with `orca terminal send`, or running `orchestration worker-stop` because the pane was `terminal_busy`.
- Orca: reading the result as soon as the `worker_done` mail arrives — the turn may still be writing its answer; wait for `tui-idle` first.
