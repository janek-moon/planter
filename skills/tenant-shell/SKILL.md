---
name: tenant-shell
description: Use when a task delegated to a tmux/cmux/herdr/Herdr app/Orca session, window, pane, or surface is a plain shell command — "npm test를 옆 패널에서 돌려줘", "run this command in another split" — or the user asks for a plain shell instead of an AI agent in the target session
---

# Running a Shell Command in a Delegated Session

## Overview

Inject a shell command into the target session with a sentinel suffix so completion and success/failure are detected from the screen, not guessed.

**REQUIRED BACKGROUND:** planter:tenant defines target resolution and the monitoring contract.

## Step 1: Verify a shell prompt

Capture the target (`tmux capture-pane -p -t <target>` / `cmux read-screen --workspace <ref> --surface <ref>` / `herdr pane read <pane_id> --source recent-unwrapped --lines 20`). The last line must be a shell prompt. If another program is running, STOP and report.

## Step 2: Inject with a sentinel

Pick a unique id (e.g. `id=$(date +%s)`) — resolve it YOURSELF before building the payload; the string you send must contain the literal id, never an unresolved `$(...)`. Wrap the command:

```
<command> && echo "PLANTER_DONE_<id>" || echo "PLANTER_FAIL_<id>"
```

Send it literally, then Enter as a separate event:

- tmux: `tmux send-keys -t <target> -l '<wrapped command>'` then `tmux send-keys -t <target> Enter`
- cmux: `cmux send --surface <ref> '<wrapped command>'` then `cmux send-key --surface <ref> enter`
- herdr: `herdr pane run <pane_id> '<wrapped command>'` — sends text and Enter atomically, so no separate Enter
- Herdr app: see the Herdr app section below — it uses a different wrapper
- Orca: see the Orca section below — the Herdr app wrapper, polled

The payload for `cmux send` must stay single-line with no `\n`/`\r`/`\t` two-character escape sequences — cmux interprets those as Enter/Tab keys and would submit mid-string.

Re-capture once and confirm the typed command is visible at the prompt (or output has started) before reporting it as delegated.

## Step 3: Detect completion

Poll per the monitoring contract, reading scrollback:

```
tmux capture-pane -p -J -S -200 -t <target> | grep -E '^PLANTER_(DONE|FAIL)_<id>$'
```

```
cmux read-screen --workspace <ref> --surface <ref> --scrollback | grep -E '^PLANTER_(DONE|FAIL)_<id>$'
```

```
herdr pane wait-output <pane_id> --regex '(?m)^PLANTER_(DONE|FAIL)_<id>$' --source recent-unwrapped --timeout 600000
```

herdr blocks until the match instead of polling; `.result.matched_line` says DONE or FAIL and `.result.read.text` carries the output. On `timeout`, report interim status and wait again.

**Anchor the match to the whole line.** The typed command itself also contains the sentinel text; only the echoed result appears alone on its own line. `-J` joins wrapped lines, so a wrapped fragment of the long typed command cannot start a physical line and false-match.

## Herdr app

A new target is a shell split from planter:tenant Step 2 (no `argv`). Either way, Step 1 checks the prompt first with `hc read <t> --lines 20` — a just-opened shell may still be loading its startup files; read again until the prompt shows. Then use a sentinel. `hc wait --output` matches a plain substring anywhere, not a whole line, so the typed command must not contain the text it waits for — split the literal with an empty quote pair:

```
<command>; echo "PLANTER_END_""<id>=$?"
```

Start the wait first, in the background, because it only sees output printed after it starts: `hc wait <t> --output 'PLANTER_END_<id>=' --timeout 600`. Then `hc send <t> '<wrapped command>'` (text and Enter in one call). When the wait returns `reason: output`, read the result line `PLANTER_END_<id>=<code>` from `hc read <t> --lines 200` — `0` is DONE, anything else FAIL. On `reason: timeout`, report interim status and wait again.

## Orca

A new target is a shell split from planter:tenant Step 2 (no `--command`). Step 1 checks the prompt with `orca terminal read --terminal <handle> --screen --json` — a just-opened shell may still be loading its startup files; read again until the prompt shows. Then note where the output stream stands: `orca terminal read --terminal <handle> --json` → `.result.terminal.nextCursor`. `null` means this terminal has no cursors to page: poll with `--screen` instead of `--cursor`, and look for the result line there.

Use the wrapper from the Herdr app section, so the result line carries the exit code:

```
<command>; echo "PLANTER_END_""<id>=$?"
```

`orca terminal send --terminal <handle> --text '<wrapped command>' --enter --json` sends text and Enter in one call. Orca has no blocking wait on output, so poll per the monitoring contract (every 15–30 s), reading only what came after the cursor:

```
orca terminal read --terminal <handle> --cursor <cursor> --limit 1000 --json | jq -r '.result.terminal.tail[]' | grep -E '^PLANTER_END_<id>=[0-9]+$'
```

A whole line `PLANTER_END_<id>=<code>` is the result — `0` is DONE, anything else FAIL; the echoed command cannot match because of the split quote and the `$?`. When `.result.terminal.limited` is true and `.nextCursor` differs from `.latestCursor`, there is more to read: page on from `.nextCursor`. The lines between the command and the sentinel are the output for the report. `orca terminal wait --for exit` waits for the terminal itself to exit, not for a command in it.

## Step 4: Report

Report DONE/FAIL plus the output lines between the command and the sentinel. On FAIL, include the error output verbatim — do not paraphrase.

Fire-and-forget: skip Steps 3–4 (see planter:tenant).

## Common Mistakes

- Matching the sentinel without line anchors and "detecting" completion instantly from the echoed command line.
- Joining the command and Enter in one send — quoting bugs swallow the newline.
- Forgetting that `$(...)` inside the payload expands in the TARGET shell — intentional only if the user's command wants that.
