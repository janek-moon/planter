---
name: workshop
description: Use when a task needs its own place to live — from an issue or not — "ABC-123 작업 시작해줘", "이 이슈로 worktree 열어줘", "이슈 만들고 브랜치 파줘", "이슈 없이 worktree만 열어줘", "start work on ABC-123", "open a worktree for this" — takes a Jira/Linear issue key, files one, or works without any issue, then opens a git worktree in a new herdr workspace, Herdr app space, or Orca workspace named after the work
---

# Starting Work in Its Own herdr or Orca Workspace

## Overview

Turn a piece of work into a place to do it: resolve the issue, file one, or skip the tracker entirely, then open a git worktree on a conventionally named branch and label the workspace with the work, and start an idle agent in each of its three panes. It stops there — prompting those agents is planter:collab's or planter:tenant's job.

## Step 0: herdr, the Herdr app, or Orca only

Requires `$HERDR_ENV` = `1` (herdr), `$HC_TERMINAL_ID` set with `herdr-app status` exiting 0 (the Herdr app), or `$ORCA_TERMINAL_HANDLE` set with Orca's runtime reachable (Orca) — see planter:tenant for the checks and for telling them apart. There is no tmux/cmux equivalent. If none holds, STOP and report. Steps 1, 2, and 6 are the same for all three; in the Herdr app, Steps 3–5 follow the **Herdr app** section below instead, and in Orca the **Orca** section.

## Step 1: Resolve the issue

**Key given** (`ABC-123`, `XYZ-456`): look it up through whichever tracker MCP is connected — Linear and/or Jira. Both connected: query both, the one that returns the issue wins; if both return one, ask which. Nothing connected, or the key is not found: STOP and report. Never invent a title, and never create a new issue to cover a key that did not resolve.

**No key**: ask which of the two the user wants as a choice dialog — AskUserQuestion in Claude Code, `request_user_input` in Codex — whenever that tool is available this turn, otherwise in plain prose. Ask even when the user already said which — this is the last point before a tracker gets touched, and answering is one click or one word. Offer "File an issue" only when a tracker MCP is actually connected; when none is, say so and continue without an issue.

The two options:
- **File an issue** — ask what the work is and the destination (Linear team / Jira project), then follow **Filing issues** below. Continue with the key of the issue this workspace will carry.
- **No issue** — do not touch a tracker at all. Ask for the work in a sentence, and carry that instead of an issue.

Keep from the issue: key, title, type, URL. Working without one, keep just that sentence.

## Filing issues

Every issue planter files follows this section, here and in planter:sweep.

**Shape by size.** An epic is the work as a whole, a story is a use case, a task is one detailed feature.

| The work is | File |
|---|---|
| one detailed feature | a task |
| one use case with several features | a story and its tasks |
| several use cases | an epic, its stories, and their tasks |

**Map to the tracker.**

| Level | Linear | Jira |
|---|---|---|
| Epic | Project | Epic |
| Story | Issue | Story |
| Task under a story | Sub-issue (`parentId`) | Sub-task, with `parent` |
| Task on its own | Issue | Task |

Jira: read the project's real types first (`getJiraProjectIssueTypesMetadata`), because names and levels differ per project. When the project cannot express the hierarchy (a type is missing, or the type takes no parent), tell the user and ask.

**What goes in an issue.** These apply to every field you write: description, comments, and Linear's "Agent notes".
- Epic: the purpose and the scope.
- Story: what the user can do once it is done.
- Task: the capability needed and its completion criteria.
- To identify a problem, also include what was observed: reproduction steps, the error and where it appeared, an external contract the work must meet.

An issue describes the work needed and stops there. How to build it — files to change, function design, code, library choices, implementation order — is analyzed in the workspace that does the work (planter:collab Step 4). This overrides the Linear MCP's advice to keep implementation plans in "Agent notes".

**Confirm, then create.** Read back the whole tree: each issue's type, title, and body, the destination, assignee yourself. In the same read-back, settle which single issue this workspace carries; its key names the branch and label. Create only after the user confirms. Create parents first and link children by the returned keys. If a create fails partway, report the keys already made and reuse them on retry, so nothing is filed twice.

## Step 2: Derive the names

Branch — `<type>/<KEY>-<slug>`, same shape for both trackers. Without an issue the key drops out and the slug carries the whole name (`feat/parallel-upload-retry`). The key-casing rule below then has nothing to derive from; the rest still applies:
- Type is the kind of work, not just the issue type: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`. An issue typed as a bug means `fix`; otherwise read the title — or, with no issue, the sentence from Step 1 — and ask when it does not clearly map to one of these.
- Key keeps its uppercase form (`feat/ABC-123`, `feat/XYZ-456`).
- Slug is a short English phrase for what the work is, about three or four words (`fix/ABC-123-i18n-selector-drift`). A Korean title is not transliterated — write the English phrase yourself. Dropping the slug is only an option when a key carries the name (`feat/ABC-123`); without an issue the slug is the whole name, and `feat/` is not a valid branch name. If the work will not condense into an English phrase, ask the user for one rather than shipping a transliteration.
- Linear issues carry a `gitBranchName` (`<username>/abc-123-<title>`). Do not adopt that format on your own — but a repo may genuinely be full of such branches, because they were made from Linear. That is a repo convention to weigh in the check below, not a reason to build the name that way yourself.
- Confirm against the repo before committing to a name: `git branch -a --format='%(committerdate:short) %(refname:short)' --sort=-committerdate | head -20`. Match the shape you see — prefix style, key casing, whether a slug is used at all.
- Repos are often mixed (one repo here carries both `feat/ABC-123` and a Linear-generated `<username>/abc-124-...` in the same month). When the recent branches disagree on shape, say what you found and ask which to use. Only the no-transliteration rule stands regardless: an existing branch with a Korean slug is not a reason to write another one.

Workspace label: `<KEY> <title>`, matching how issue workspaces already read in the sidebar. Use the title alone if the user asks for that. Without an issue, the label is the work in a few words — the sentence from Step 1, trimmed to what fits a sidebar.

Work name: `<repo>-<branch>` lowercased, with every character outside `[a-z0-9_-]` turned into `-` (a dot too, because Compose rejects it), then `-` and the first six hex digits of the SHA-1 of the exact `<repo>/<branch>`: `printf %s "<repo>/<branch>" | shasum | cut -c1-6` (`sha1sum` where `shasum` is missing). `feat/ABC-123-x` in repo `shop` → `shop-feat-abc-123-x-e1f7ce`. The hash is there because flattening alone folds different branches into one name — `feat/ABC-123-a.b` and `feat/ABC-123-a-b` would both become `shop-feat-abc-123-a-b`, and planter:sweep would then remove the other work's resources as its own. `<repo>` is the main checkout's folder name (`basename "$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")"`). The repo is part of it because one issue often opens the same branch in two repos at once, and those two works must not share a Compose project. Everything the work starts outside the checkout carries it — the Compose project, containers, simulators, the browser task space (planter:collab Step 6 makes the panes create them under it; planter:sweep Step 3 finds them by it). Every pane holds it as `$PLANTER_WORK` (Step 5).

Base: `git symbolic-ref --short refs/remotes/origin/HEAD` — it already resolves per repo (`origin/develop`, `origin/development`, `origin/main`), so do not assume `main`. If the ref is unset, ask instead of guessing. A base the user named wins.

## Step 3: Open the worktree

Bring the base up to date first, every time — `origin/<base>` is a remote-tracking ref, and only a fetch moves it:

```
git fetch origin
```

Fetch fails (offline, auth): STOP and report — do not create the branch from a base you could not refresh.

Also note whether the branch already exists locally (`git rev-parse --verify --quiet refs/heads/<branch>`). An existing branch is checked out as it is — `--base` only seeds a new one — so it needs the rebase in Step 4 whichever way the worktree opens.

```
herdr worktree create --cwd "$PWD" --branch <branch> --base <base> --label "<label>" --no-focus
```

- Read `.result.workspace.workspace_id`, `.result.workspace.worktree.checkout_path`, and `.result.root_pane.pane_id` from the JSON. The checkout lands under `~/.herdr/worktrees/<repo>/<branch lowercased, every / turned into ->`.
- `--label` becomes the workspace name — no separate rename call.
- `--no-focus` leaves the user where they are. Pass `--focus` only when they asked to jump there.
- Any error other than the one below: STOP and report the JSON error as-is. Do not retry with a different branch name.
- Error `worktree_create_failed` with `already exists`: the worktree is already on disk. Reuse it — `herdr worktree open --cwd "$PWD" --branch <branch> --label "<label>" --no-focus` returns `already_open: true` and renames the workspace to the new label. The existing branch is rebased onto the fetched base in Step 4, once its panes have been checked.

## Step 4: Lay out the three panes

Every issue workspace gets the same three: `planner` down the left side, `reviewer` top right, `worker` below it. The root pane becomes the planner, so only two splits are needed (`--ratio` defaults to 0.5, which is the shape these workspaces already have):

```
herdr pane rename <root_pane_id> planner
herdr pane split --pane <root_pane_id> --direction right --cwd "<checkout_path>" --no-focus
herdr pane rename <pane_id from that response> reviewer
herdr pane split --pane <reviewer_pane_id> --direction down --cwd "<checkout_path>" --no-focus
herdr pane rename <pane_id from that response> worker
```

Each split returns the new pane at `.result.pane.pane_id` — rename that one, not the root. The second split cuts the reviewer pane, not the root, so the planner keeps the full height. `--cwd` matters because only the root pane inherits the checkout path; without it the splits open wherever the caller was.

Reuse path (`already_open: true`): list what is there with `herdr pane list --workspace <workspace_id>` before touching anything. Label only what is missing, and run only the splits needed to get back to three — never a second set. If three panes exist but carry no labels, `herdr pane layout --pane <root_pane_id>` gives their positions: the full-height one on the left is the planner, top right the reviewer, below it the worker.

Then, when the branch existed before this run (Step 3), rebase it onto the fetched base — only after seeing the panes, never under a running agent:
1. Every pane must be empty or hold an agent that is `idle` or `done` (`herdr pane get <pane_id>`). `working`, `blocked`, or `unknown`: STOP and report.
2. No rebase may already be in progress: `git -C <checkout_path> rev-parse --git-path rebase-merge` and `--git-path rebase-apply` must not exist as directories. Either one does: STOP and report — that state is not yours.
3. `git -C <checkout_path> status --porcelain --untracked-files=all` must print nothing. Any output: STOP and report.
4. The branch is already on origin (`git ls-remote --exit-code --heads origin <branch>`): ask before rebasing — rewriting published commits means the next push must be `git push --force-with-lease`. Declined: leave the branch as it is and say so.
5. `git -C <checkout_path> rebase --no-autostash <base>`. Any nonzero exit — a conflict or anything else: `git -C <checkout_path> rebase --abort`, then STOP and report. The check in 2 makes any rebase state now this run's own.

Never stash, clean, or resolve anything yourself.

## Step 5: Start the agents

Each pane gets its agent, launched but not prompted. Defaults:

| Pane | Kind | Model | Effort | Flags after `--` |
|------|------|-------|--------|------------------|
| planner | claude | `opus` | high | `--model opus --effort high` |
| worker | claude | `opus` | medium | `--model opus --effort medium` |
| reviewer | codex | newest Sol | medium | `-m <sol> -c model_reasoning_effort=medium` |

`opus` is claude's alias for the newest Opus. Codex has no such alias, so `<sol>` is read from its model catalog right before the start:

```
codex debug models | jq -r '[.models[] | select(.visibility == "list" and (.slug | endswith("-sol")))] | sort_by(.priority) | .[0].slug'
```

Empty output or an error: STOP and report, do not guess a slug.

The user can override kind, model, and effort per pane in the request ("reviewer는 claude effort high로", "worker는 sonnet으로", "worker codex high"). Map them onto the kind's flags: claude `--model <alias or id>` and `--effort <low|medium|high|xhigh|max>`, codex `-m <slug>` and `-c model_reasoning_effort=<level>`. A kind named without a model gets that kind's default model above (claude `opus`, codex newest Sol). An effort the kind does not accept fails `agent start` — report it and ask, do not guess a nearby level. If `command -v codex` fails: a default codex reviewer runs as claude `opus` with the same effort, and you say so; a codex the user asked for by name means STOP and report.

Which panes: on a fresh workspace, all three. On the reuse path, only a pane whose `.agent` is empty and whose screen (`herdr pane read <pane_id> --source visible --lines 5`) shows a shell prompt. A running agent stays as it is; anything else is reported, never typed into. If the user named a kind or effort for a pane that already runs an agent, say that the running one was kept and ask whether to restart it — never stop it yourself.

A pane's shell does not inherit the caller's environment, so every pane you start, whatever its kind, first gets the work name (Step 2) in one command: `herdr pane run <pane_id> "export PLANTER_WORK=$(printf %q "<work name>") COMPOSE_PROJECT_NAME=$(printf %q "<work name>")"`. These two are always exported — `COMPOSE_PROJECT_NAME` keeps a `docker compose up` in this work's own project even when nobody passes `-p`. Then the profile: the agents run under the same profile as the session running this skill, so check your own for `CLAUDE_CONFIG_DIR` and `CODEX_HOME` and export every one that is set into the same panes — the planner needs the reviewer's profile too, to restart it later (planter:collab Step 0). Let `printf %q` quote each value so nothing in it is reinterpreted on either side: `herdr pane run <pane_id> "export CODEX_HOME=$(printf %q "$CODEX_HOME")"`. In the pane that will run codex under a non-default `CODEX_HOME`, start its daemon first, ending with a sentinel unique to this call (`<tok>` = e.g. `date +%s%N`): `herdr pane run <pane_id> '(cd ~ && codex app-server daemon start >/dev/null); echo daemon-<tok>-$?'`. Read the pane for up to 30 s for a whole line `daemon-<tok>-0` — the echoed command shows `-$?`, so it cannot match. Any other number, or nothing within 30 s: STOP and report. Neither profile variable set: only the two work-name exports. A profile carried by a secret (`CLAUDE_CODE_OAUTH_TOKEN`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`) is never typed into a pane — the value would sit on screen and in shell history; ask the user how that profile is launched instead.

```
herdr agent start <role>-<workspace_id lowercased> --kind <kind> --pane <pane_id> -- <flags>
```

The workspace id in the name keeps it unique — every issue workspace has a planner, worker, and reviewer. Start the three one after another; each call returns once its agent is ready for input. On `timeout` — typically a trust dialog for the fresh checkout — read the pane and report what it says, as planter:tenant-claude describes; do not answer it.

## Herdr app: Steps 3–5

The app has no worktree command, so git makes the checkout and the app gets a space for it. Same rules as above where not restated: fetch first, never retry under another branch name, rebase an existing branch only after the checks in Step 4, never stash or resolve anything yourself.

**Step 3 — checkout.** `git fetch origin` (fails: STOP). The path follows herdr's layout so both front ends find the same checkouts: `~/.herdr/worktrees/<repo>/<branch lowercased, every / turned into ->` (`feat/ABC-123-x` → `feat-abc-123-x`), where `<repo>` is the main checkout's folder name (`basename "$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")"`).
- `git worktree list --porcelain` already shows the branch checked out: reuse that path as it is.
- Otherwise the branch exists locally: `git worktree add <path> <branch>`. It does not: `git worktree add --no-track -b <branch> <path> <base>` — without `--no-track` the new branch would track the base (`origin/main`), and a later push or pull would aim at the base branch.
- Any error: STOP and report it as-is.

**Step 3 — space.** Look in `herdr-app ls` for a space whose `.folder` is the checkout path. Found: reuse it, and rename it to the label (`herdr-app do space.rename --id <space> --name "<label>"`). Not found:

```
herdr-app do space.new --name "<label>" --folder "<checkout_path>" --tab main --argv '<planner argv>'
```

`<planner argv>` is the JSON array `["<$SHELL>", "-lic", "<env><planner command>; exec \"$SHELL\" -l"]` from Step 5 — build it with a JSON encoder, not by hand. It returns `{ "space", "tab", "terminal" }` and switches the window to the new space — there is no no-focus option. Unless the user asked to jump there, switch back to the space you run in (`.labels["herdr.space"]` of `hc get "$HC_TERMINAL_ID" --json`, read before `space.new`) once Step 5 has opened its splits — they focus the new space again: `herdr-app do space.select --id <that space>`.

**Step 4 — panes.** Same shape as herdr: `planner` down the left side, `reviewer` top right, `worker` below it. The space's first terminal is the planner. A terminal added with `hc run --label herdr.space=…` lands wherever the window's layout puts it (three columns), so the other two are opened as splits instead, in Step 5. The app keeps no terminal name for them, so every role is marked with an hc label — `hc label <t> planter.role=<planner|worker|reviewer>` — and found by it: walk the space's terminals in `herdr-app ls` and read `.labels["planter.role"]` from `hc get <t> --json`. Label the planner as soon as `space.new` returns.

Reuse path: list the space's terminals in `herdr-app ls` before touching anything, and create only what is missing — never a second worker or reviewer. The rebase checks of Step 4 apply unchanged, with `hc get <t> --json` `.status.state` in place of `herdr pane get` (no `.status.app` means a bare shell).

**Step 5 — agents.** Defaults, overrides, and the codex fallback are the table above. Command per kind: claude `claude --model <model> --effort <level>`, codex `codex --no-daemon -m <model> -c model_reasoning_effort=<level>` (`--no-daemon` is required under hc; the daemon setup above does not apply here). `<env>` is always `PLANTER_WORK=<work name> COMPOSE_PROJECT_NAME=<work name> ` (Step 2), followed by the profile — `CLAUDE_CONFIG_DIR=<value> CODEX_HOME=<value> ` for whichever of the two your own environment sets — each value quoted with `printf %q`, into every terminal whatever its kind. A secret-carried profile is still never put on a command line.

- Planner: a new space starts it through `--argv` above. On the reuse path, a planner terminal at a shell prompt (`hc read <terminal> --lines 5`) gets `hc send <terminal> '<env><command>'`. Do not type into the shell of a space you just made: its startup files may still be loading, and the typed Enter then lands on claude's trust dialog and picks "No, exit".
- Reviewer, then worker — the reviewer a split of the planner pane, the worker a split of the reviewer pane (each `.pane` id from `herdr-app ls` or the `terminal.open` result). `terminal.open` splits the focused pane, so focus the pane to split first, every time:
  ```
  herdr-app do pane.focus --pane <planner_pane>
  herdr-app do terminal.open '{"place": "right", "folder": "<checkout_path>", "argv": ["<$SHELL>", "-lic", "<env><reviewer command>; exec \"$SHELL\" -l"]}'
  herdr-app do pane.focus --pane <reviewer_pane>
  herdr-app do terminal.open '{"place": "down", "folder": "<checkout_path>", "argv": ["<$SHELL>", "-lic", "<env><worker command>; exec \"$SHELL\" -l"]}'
  ```
  Build each JSON object with a JSON encoder, not by hand. Each call returns `{ "pane", "terminal" }`; label that terminal with its role right away. Right off the planner, then down off the reviewer, gives the full-height planner on the left and the worker under the reviewer. The login shell loads the user's `PATH` (a bare `codex` fails to spawn without it), and `exec "$SHELL" -l` leaves a shell behind if the agent exits.
  Then switch back to your own space with `space.select` (Step 3).

After each start, `hc wait <t> --timeout 60` returns `idle` once the agent is ready for input; confirm `hc get <t> --json` shows the expected `.status.app` (`claude-code` or `codex`). Anything else — typically a trust dialog for the fresh checkout — read the screen (`hc read <t> --lines 50`) and report it; do not answer it. On the reuse path, a terminal that already runs an agent (`.status.app` set) is kept as it is, as above; if its `.status.app` is not the kind that role should run, say so and ask — never stop it yourself.

## Orca: Steps 3–5

Orca has its own worktree command, and it opens the workspace with it. Same rules as above where not restated: fetch first, never retry under another branch name, rebase an existing branch only after the checks in Step 4, never stash or resolve anything yourself. Every `orca` call takes `--json` and runs outside the tool's sandbox (planter:tenant).

**Step 3 — checkout and workspace.** `git fetch origin` (fails: STOP).

- `git worktree list --porcelain` already shows the branch checked out: reuse that path — unless it is the main checkout (the first `worktree` entry): then STOP and report, because the panes and the rebase would land in the user's main workspace and planter:sweep could never remove it. Otherwise never call `worktree create` for it — Orca would not refuse, it would quietly make a second branch named `<branch>-2`. Find its workspace with `orca worktree show --worktree "path:<checkout_path>" --json` and keep `.result.worktree.id`. Not found: the checkout exists but Orca does not track it — STOP and report.
- Otherwise:

  ```
  orca worktree create --name "<branch, every / turned into ->" --branch <branch> --base-branch <base> --no-parent --json
  ```

  Read `.result.worktree.id` (`<repo id>::<path>`) and `.result.worktree.path` — the checkout lands under Orca's own workspace folder, not `~/.herdr/worktrees`, so take the path from the reply. `--branch` uses the name exactly as given; a branch that exists locally and is not checked out anywhere is checked out as it is, and `--base-branch` only seeds a new one. `--no-parent` keeps the work from being filed under whatever workspace you happen to run in. Check `.result.worktree.branch` is `refs/heads/<branch>`: anything else means Orca renamed it — STOP and report, do not continue on the other name. It does not switch the user's view; pass `--activate` only when they asked to jump there.
- Either way, name the workspace: `orca worktree set --worktree "id:<worktree id>" --display-name "<label>" --json`.
- Work with an issue, new or reused checkout alike: link it with `orca reference add "<issue URL>" --worktree "id:<worktree id>" --json`. The key in the label and branch links nothing, and Orca's task list only shows a workspace under an issue that is linked. Pass the full URL: it works for Jira and Linear alike without a lookup, and a link that is already there is left as it is. If only this call fails, say so in the report and carry on.
- Any other error: STOP and report it as-is.

**Step 4 — panes.** Same shape: `planner` down the left side, `reviewer` top right, `worker` below it, all in one tab. `orca terminal list --worktree "id:<worktree id>" --json` lists the workspace's terminals; a new workspace has one shell, which becomes the planner (the repo's settings may have opened more — use the first shell and leave the others alone). Roles are pane titles: `orca terminal set-pane-title --terminal <handle> --title <planner|reviewer|worker> --json`, found again as `.paneTitle` in that list. The other two are opened as splits in Step 5. Title the planner only after the first split exists: on a workspace that was just created the title call on its lone terminal comes back `ok: false`, and succeeds once the tab has been split. Check `ok` on every title call — an untitled pane cannot be found again.

Reuse path: list before touching anything, and create only what is missing — never a second worker or reviewer. The rebase checks of Step 4 apply unchanged, with this in place of `herdr pane get`: `orca worktree ps --json` → `agents[]` of the workspace whose `.worktreeId` is the worktree id, each joined to a terminal by `.paneKey` = `<tabId>:<leafId>`. A pane is safe when it has no `agents[]` row and its screen shows a shell prompt, or its agent's `.state` is `done` — an agent sitting at its prompt reads `done`, even one that was never prompted. `working`, `blocked`, `waiting`, or no state: STOP and report.

**Step 5 — agents.** Defaults, overrides, and the codex fallback are the table above. Command per kind: claude `claude --model <model> --effort <level>`, codex `codex -m <model> -c model_reasoning_effort=<level>` (the daemon setup above is herdr's and does not apply). `<env>` is the Herdr app's: always `PLANTER_WORK=<work name> COMPOSE_PROJECT_NAME=<work name> `, then `CLAUDE_CONFIG_DIR=<value> CODEX_HOME=<value> ` for whichever your own environment sets, each value quoted with `printf %q`, into every pane whatever its kind. A secret-carried profile is still never put on a command line. `--command` takes one string, written here inside single quotes: a value that itself contains a single quote would end it early — STOP and report rather than guess at the quoting.

- Reviewer, then worker — the reviewer a split of the planner, the worker a split of the reviewer:
  ```
  orca terminal split --terminal <planner_handle> --direction vertical --command '<env><reviewer command>; exec "$SHELL" -l' --json
  orca terminal split --terminal <reviewer_handle> --direction horizontal --command '<env><worker command>; exec "$SHELL" -l' --json
  ```
  Each returns the new pane at `.result.split.handle`; title it with its role right away, and title the planner after the first of them. `vertical` splits left/right and `horizontal` top/bottom, so this gives the full-height planner on the left and the worker under the reviewer. A split opens in the checkout and leaves the user's focus where it was. `exec "$SHELL" -l` leaves a shell behind if the agent exits.
- Planner: read its screen (`orca terminal read --terminal <planner_handle> --screen --json`) until it shows a shell prompt — a shell that was just opened may still be loading its startup files — then `orca terminal send --terminal <planner_handle> --text '<env><planner command>' --enter --json`.
- On the reuse path, only a pane with no agent and a shell prompt on screen gets one, started the way the planner is. A running agent stays as it is; if its `.agentIdentity` is not the kind that role should run, say so and ask — never stop it yourself.

After each start, `orca terminal wait --terminal <handle> --for tui-idle --timeout-ms 60000 --json`, then confirm `orca terminal show --terminal <handle> --json` gives the expected `.result.terminal.agentIdentity` (`claude` or `codex`; it can trail the wait by a few seconds). The wait is also satisfied by a dialog — typically the trust prompt for the fresh checkout — so read the screen; report a dialog, do not answer it.

## Step 6: Report

Workspace (or space; in Orca the worktree id) and label, checkout path, branch, the work name, the issue URL when there is one, and each pane with the agent, kind, model, effort, and profile it runs. The agents sit idle — the work itself starts when the user runs planter:collab in the planner pane, or hands a task over through planter:tenant.

## Common Mistakes

- Creating an issue because a given key did not resolve — report the miss instead.
- Reaching for Linear's `gitBranchName` because it is there — build the name from the repo's convention instead.
- Transliterating a Korean title or sentence into the slug — write a short English phrase instead.
- Dropping the slug when there is no key: `feat/` alone is a name git refuses.
- Removing a worktree to retry: `herdr worktree remove` deletes the checkout but leaves the branch behind, so the retry collides with the same branch name.
- Opening the worktree with `--focus` and yanking the user out of what they were doing.
- Creating the worktree without `git fetch origin` first — the branch starts from a stale base.
- Stashing or resolving a rebase conflict yourself on the reuse path — abort and report instead.
- Running `pane run` exports into a pane that already runs an agent — the text lands in its input box.
- Orca: calling `worktree create` for a branch that is already checked out — it succeeds on a new branch named `<branch>-2`.
- Orca: predicting the checkout path instead of reading it from the reply.
