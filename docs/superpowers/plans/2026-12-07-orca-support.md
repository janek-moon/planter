# Orca Support Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Every planter skill works inside Orca the way it works in herdr and the Herdr app.

**Architecture:** Each `SKILL.md` gains an `## Orca` section (tenant: paragraphs inside its existing steps, as the Herdr app has). Shells are driven with `orca terminal …`; agent work is handed over as an Orca Task with `orca orchestration worker-start --terminal`, so the three visible panes stay.

**Tech Stack:** Markdown skill files; the `orca` CLI (1.4.294); git.

**Spec:** `docs/superpowers/specs/2026-12-07-orca-support-design.md` — findings 1–22, "Rules that follow", and the parity table are the source for every command below.

## Global Constraints

- Detection: `$ORCA_TERMINAL_HANDLE` set and `orca status --json` → `.result.runtime.reachable` is `true`. `TERM_PROGRAM=Orca` is not the check.
- Own workspace is always `--worktree "id:$ORCA_WORKTREE_ID"`, never `current` or `active`.
- A pane is found by `.paneTitle`, never by `.title`.
- `--direction vertical` = left/right, `horizontal` = top/bottom.
- Agent work never goes through `orca terminal send`; that command is for shells and for starting an agent CLI at a shell prompt.
- Every `orca orchestration` command that starts or lists carries `--environment local`.
- Multi-line text goes through a file (`--spec-file`, `--body-file`), written to the scratch directory; no heredocs.
- Never: `orca orchestration reset`, `worker-stop` to free a pane, `orca terminal close --worktree … --all`, `orca worktree rm --force`, a polling loop on `orchestration check`.
- `orca` talks to a local socket: run it outside the tool's sandbox, as the skills already say for `herdr`/`hc`.
- tmux, cmux, herdr, and Herdr app text is not changed except where a sentence lists the backends.
- Version `0.18.0` in both `plugin.json` files.

## Review Focus

1. A pane's Dispatch id is lost (compaction, restarted agent): `worker-start` answers `terminal_busy` and the skill must say to take the id from that error — owned by Task 4.
2. A pane ends its turn without `worker_done` (seen with codex): the `finished` escalation must read as a normal ending, not a failure — Tasks 2 and 4.
3. The branch is already checked out in a worktree: `worktree create` would silently make `<branch>-2` — Task 3.
4. sweep removes the checkout the planner lives in: the record must be written first — Task 5.
5. The caller's shell cwd is elsewhere (after `cd <main_checkout>` in sweep): `--worktree current` resolves to the wrong workspace — Tasks 1 and 5.

Each is pinned by a grep in Task 6 and, where it can be run without the user's trackers, by the live check in Task 7.

---

### Task 1: tenant

**Files:** Modify `skills/tenant/SKILL.md`

- [ ] Frontmatter `description`, title, and Overview name Orca beside the others.
- [ ] Step 1: add the table row (Global Constraints: Detection); extend the inside-only paragraph and the "set together → ask" rule to `$ORCA_TERMINAL_HANDLE`.
- [ ] Step 2: add an **Orca** block — Exists: `orca terminal list --worktree "id:$ORCA_WORKTREE_ID" --json`, match `.result.terminals[].paneTitle`; `.agentIdentity` says what runs there. Create: `orca terminal split --terminal "$ORCA_TERMINAL_HANDLE" --direction <vertical|horizontal> --json` → `.result.split.handle`; then `orca terminal set-pane-title --terminal <handle> --title <name>`. Direction, unless the user named one: `vertical` (right), since the CLI reports no pane size. Focus stays put. No worktree or tab unless asked.
- [ ] Step 3: `orca terminal read --terminal <handle> --screen --json` (`.result.terminal.tail`), `orca terminal show` for `.agentIdentity`.
- [ ] Monitoring contract: an Orca paragraph — agents report through orchestration (see the runner), shell by sentinel poll; sandbox sentence adds `orca`.
- [ ] Common Mistakes: `--worktree current` from another cwd; matching `.title`; typing a task into an agent pane with `terminal send`.

### Task 2: runners

**Files:** Modify `skills/tenant-claude/SKILL.md`, `skills/tenant-codex/SKILL.md`, `skills/tenant-shell/SKILL.md`

**Consumes:** Task 1's handle and `paneTitle`.

- [ ] tenant-claude `## Orca`, three numbered items like the Herdr app section:
  1. Launch or reuse — `.agentIdentity` = `claude` → reuse. Else new split with `--command '<env>claude <flags>; exec "$SHELL" -l'`, or `orca terminal send --terminal <h> --text '<env>claude <flags>' --enter` into a shell the user already has at a prompt (never a just-opened shell). Then `orca terminal wait --terminal <h> --for tui-idle --timeout-ms 60000`, re-read `.agentIdentity` for up to ~10 s, read the screen; a dialog is reported, not answered. `<env>` = `CLAUDE_CONFIG_DIR=<printf %q value> ` when the caller sets it.
  2. Hand over — write the prompt to a file; `orca orchestration worker-start --environment local --spec-file <f> --task-title "<short>" --terminal <h> --json` → `.result.dispatchId`. `terminal_busy` → spec's **Which Dispatch** rule with `orca orchestration send --environment local --to dispatch:<id> --subject "<short>" --body-file <f> --json`.
  3. Wait and read — `orca orchestration check --environment local --wait --timeout-ms 600000 --json` (filter keepalive lines); then the spec's **Reading a result** and **A worker's question** rules, with `orca orchestration worker-read --dispatch <id> --json`. Timeout = interim report, wait again. Fire-and-forget: stop after `state: ready`.
- [ ] tenant-codex `## Orca`: as tenant-claude with `codex <flags>` (`.agentIdentity` = `codex`, `<env>` = `CODEX_HOME=…`); a codex turn ends with `worker_done` or the `finished` escalation, both normal; existing codex notices apply.
- [ ] tenant-shell: Step 1 read command gains the Orca form; Step 2 bullet points to a new `## Orca` section: take `.result.terminal.nextCursor` from a read, send `<command>; echo "PLANTER_END_""<id>=$?"` with `orca terminal send --terminal <h> --text '<wrapped>' --enter --json`, poll `orca terminal read --terminal <h> --cursor <c> --limit 1000 --json` every 15–30 s for a whole line `PLANTER_END_<id>=<code>`.
- [ ] Frontmatter descriptions of all three name Orca.

### Task 3: workshop

**Files:** Modify `skills/workshop/SKILL.md`

- [ ] Frontmatter, title line, Overview, Step 0 admit Orca ("Steps 3–5 follow the **Orca** section").
- [ ] New `## Orca: Steps 3–5` after the Herdr app section:
  - Step 3 — fetch (fails: STOP). `git worktree list --porcelain` shows the branch → reuse that path; `orca worktree show --worktree "path:<checkout>" --json` must find a workspace, else STOP and report (finding 14: never call create for a checked-out branch). Otherwise `orca worktree create --name "<branch, every / turned into ->" --branch <branch> --base-branch <base> --no-parent --json` → `.result.worktree.id`, `.result.worktree.path`; confirm `.result.worktree.branch` is `refs/heads/<branch>` (different: STOP — Orca renamed it). Then `orca worktree set --worktree "id:<id>" --display-name "<label>" --json`. No `--activate` unless asked.
  - Step 4 — planner = the workspace's terminal (`orca terminal list --worktree "id:<id>" --json`; more than one on a fresh workspace: the repo's default tabs — use the first shell, leave the rest). Titles `planner`, `reviewer`, `worker`. Reuse path and rebase: list first; spec's **Safe state** rule.
  - Step 5 — reviewer: `orca terminal split --terminal <planner> --direction vertical --command '<env><reviewer command>; exec "$SHELL" -l' --json`; worker: split the reviewer `horizontal`; title each from `.result.split.handle`. Planner: wait until `--screen` shows a prompt, then `terminal send … --enter`. Commands: claude `claude --model <m> --effort <e>`, codex `codex -m <m> -c model_reasoning_effort=<e>`. Ready check as Task 2 item 1.
- [ ] Step 6 and Common Mistakes: "workspace (or space)" wording covers Orca; add the `-2` branch mistake.

### Task 4: collab

**Files:** Modify `skills/collab/SKILL.md`

- [ ] Frontmatter, Overview, REQUIRED BACKGROUND, Step 0 admit Orca.
- [ ] New `## Orca` section after `## Herdr app`: a mapping table (find panes, own pane, bare shell, hand-off, later hand-offs, wake, wait, read, blocked) from the spec's parity table, then prose for the four rules (**Reading a result**, **A worker's question**, **Which Dispatch**, plus "no report instruction in the prompt; end the turn after handing off"), and "record each pane's latest Dispatch id in the plan file".
- [ ] Recovery: mark the codex-daemon item herdr-only. Common Mistakes: add polling `orchestration check`, and `worker-stop` to free a pane.

### Task 5: sweep

**Files:** Modify `skills/sweep/SKILL.md`

- [ ] Frontmatter and Overview name Orca.
- [ ] Step 2 item 1 and Step 7 item 1: Orca state check (**Safe state**) and `orca terminal close --terminal <h> --json`; closing a pane with an open Dispatch mails `Worker exited without reporting` — expected.
- [ ] Step 7: an **Orca** paragraph — order is items 1–3, then item 6 (write the record), then items 4–5 as one command `cd <main_checkout> && rm -rf -- "<approved>" && git worktree remove <checkout_path> && git branch -D <branch>`, last. Item 7 on Orca: stop before that command. No item 8.

### Task 6: docs, versions, static check

**Files:** Modify `README.md`, `README.ko.md`, `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.agents/plugins/marketplace.json`

- [ ] READMEs: intro, skills table, and any herdr-only requirement line name Orca.
- [ ] Versions → `0.18.0`; descriptions name Orca where they list backends.
- [ ] Run and expect each to print a match per file listed:

```bash
grep -L "Orca" skills/*/SKILL.md README.md README.ko.md            # prints nothing
grep -n "terminal_busy" skills/collab/SKILL.md skills/tenant-claude/SKILL.md
grep -n "finished" skills/collab/SKILL.md skills/tenant-codex/SKILL.md
grep -n -- "-2" skills/workshop/SKILL.md
grep -n "ORCA_WORKTREE_ID" skills/tenant/SKILL.md skills/collab/SKILL.md skills/sweep/SKILL.md
grep -rn "worktree current\|--worktree active" skills/             # only inside a "never" sentence
grep -n '"version"' .claude-plugin/plugin.json .codex-plugin/plugin.json   # 0.18.0 twice
for f in .claude-plugin/*.json .codex-plugin/*.json .agents/plugins/*.json; do jq empty "$f"; done
```

### Task 7: live check in Orca

No file changes unless a command in the skills turns out wrong.

- [ ] In a throwaway worktree made exactly as Task 3 Step 3 says, run Steps 4–5 with `claude --model haiku` in all three panes and an `<env>` prefix: three titled panes, each `.agentIdentity` = `claude`, `PLANTER_WORK` visible in each.
- [ ] From this session (no Run of its own for the tenant path): Task 2 items 2–3 against the worker pane, then a follow-up; then tenant-shell's sentinel in a plain split.
- [ ] Task 5's final command from the throwaway planner's shell: checkout, branch, and workspace gone.
- [ ] Remove anything left; `git worktree list` and `orca worktree list` show no probe entries.
