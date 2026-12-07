# planter 🌱

**English** · [한국어](README.ko.md)

<p align="center">
  <img width="300" alt="Image" src="https://github.com/user-attachments/assets/f3cb41ee-ff64-4245-aa73-6812caca2ae2" />
</p>

Delegate tasks from a Claude Code or Codex session to named **tmux**, **cmux**,
**herdr** (the terminal app or the Herdr desktop app), or **Orca** sessions — find or create the session, run `claude` (default), `codex`, or a
plain shell in it, monitor the screen, and report the result back.

On herdr, the Herdr app, and Orca it also starts work: hand it a Jira or Linear issue and it opens a
worktree in a new workspace named after the issue, with planner, worker, and
reviewer agents already running in the checkout.

## Install

Claude Code:

```
/plugin marketplace add janek-moon/planter
/plugin install planter@planter
```

Codex:

```
codex plugin marketplace add janek-moon/planter
codex plugin add planter@planter
```

The same skills load in both; start a new session after installing.

## Skills

| Skill | Purpose |
|---|---|
| `planter:tenant` | Entry point: detects tmux/cmux/herdr/Herdr app/Orca, finds or creates the named session, routes to a runner |
| `planter:tenant-claude` | Runs the task under the `claude` CLI (default runner) |
| `planter:tenant-codex` | Runs the task under the `codex` CLI |
| `planter:tenant-shell` | Runs a plain shell command with sentinel-based completion detection |
| `planter:workshop` | herdr, Herdr app, or Orca only: takes a Jira/Linear issue, files one, or works without any issue, then opens a worktree on a conventionally named branch, names the workspace after the work, and lays out planner/worker/reviewer panes with an agent started in each; everything the work will start is named after the repo and branch |
| `planter:collab` | herdr, Herdr app, or Orca only, from the planner pane: checks with the reviewer pane that the issue is still needed, analyzes it, writes a plan, gets it approved in the reviewer pane, delegates implementation to the worker pane (the panes run Docker, simulators, and browsers in instances named after the work), triages reviewer-pane findings (and CodeRabbit's, when asked for), and opens the PR, moving the issue's status along the way — the planner never writes product code |
| `planter:sweep` | herdr, Herdr app, or Orca only, from the planner pane of finished work: finishes follow-up issues and spec edits, removes the Docker containers, simulators, worktree, and branch that belong to the work, found by the work name, and closes the workspace last |

## Usage

Just ask Claude Code or Codex:

- "Run the tests in the **build** session" / "build 세션에서 테스트 돌려줘"
- "Create a session called **deploy** and have claude fix the lint errors there"
- "Delegate `npm run build` to the build session as a plain shell command"
- "Use codex for this one"
- "Fire and forget — just send it"
- "Start ABC-123" — opens a `feat/ABC-123-…` worktree in a herdr workspace named after the issue
- "File an issue for this and open a worktree for it"
- "Open a worktree for this, no issue needed"
- "Start ABC-123, reviewer as claude effort high" — overrides one pane's default agent
- "Take ABC-123 all the way to a PR" — from the planner pane: need check, plan, reviewer-pane approval, worker-pane implementation, diff review, PR

## How it works

1. **Detect** — `$TMUX` / `$CMUX_WORKSPACE_ID` / `$HERDR_ENV` / `$ORCA_TERMINAL_HANDLE` / live-server probes pick the backend; nothing is assumed.
2. **Resolve** — the named session/workspace is reused if it exists, created and named if not.
3. **Inspect** — the target screen is captured before any keystroke is sent; occupied panes are never overwritten.
4. **Run** — the runner launches claude/codex or injects the sentinel-wrapped shell command.
5. **Monitor** — the screen is polled until the completion signal fires and output stabilizes, then the result is summarized. On herdr and the Herdr app, the agent state (`idle`/`working`/`blocked`) they report is used instead of screen polling. In Orca the task is handed over as an Orca Task (`orca orchestration worker-start` on the visible pane), and Orca mails the caller when the turn ends or stops on a prompt. Fire-and-forget skips this on request.

### Starting work (herdr, Herdr app, or Orca only)

1. **Resolve** — the issue key is looked up in whichever tracker MCP is connected, and a key that does not resolve stops the run. With no key you are asked which you want: file an issue (read back to you first) or work without one, leaving the tracker untouched.
2. **Name** — the branch follows the repo's own recent branches (prefix, key casing, slug or none); the base comes from `origin/HEAD`, not a hardcoded `main`.
3. **Open** — `git fetch origin` first so the base is current, then one `herdr worktree create` makes the checkout, the workspace, and its label; an existing worktree is reopened instead of duplicated (in Orca, `orca worktree create --branch` does the same under Orca's own workspace folder; in the Herdr app, `git worktree add` makes the checkout under the same `~/.herdr/worktrees/` path and `herdr-app` opens a space for it), and a branch that already existed is rebased onto the fresh base (a busy agent, a dirty tree, or a conflict stops the run; a branch already on origin is rebased only after you agree).
4. **Lay out** — planner, worker, and reviewer panes, all in the checkout.
5. **Start** — an idle agent in each: planner claude Opus effort high, worker claude Opus effort medium, reviewer codex with the newest Sol model effort medium. Name a different kind, model, or effort per pane in the request to override ("reviewer as claude, high", "worker on sonnet"). The agents inherit the caller's profile (`CLAUDE_CONFIG_DIR`, `CODEX_HOME`).

### Driving an issue to a PR (herdr, Herdr app, or Orca only)

1. **Check** — issue body, parent, links, and comments are compared against the latest base branch (code, history, PRs) to see whether the work is still needed. For a web or app client issue, the planner also checks the running client when one is available (a browser, or the iOS Simulator or Android emulator), captures screenshots when the screen is the evidence, and records when it could not run or reproduce it. The reviewer pane checks independently; both agreeing `proceed` continues, both agreeing `stop` ends the run with the evidence, and a disagreement that one more exchange does not settle goes to you.
2. **Analyze** — the code to change; the repo's own verification command, commit rules, review contract, and PR format from its docs.
3. **Plan** — open questions are settled from evidence first (repo docs, any reference source they point at); a plan file with numbered verification items is written outside the repo.
4. **Gate** — the reviewer pane must answer `approved` before anything is delegated; `conditional` sends the plan back.
5. **Delegate** — the worker pane implements and commits; every later fix round goes there too, never to a subagent inside the planner pane.
6. **Review** — reviewer pane always, plus the CodeRabbit CLI only when you ask for it, against the base branch; the planner triages, the worker fixes, every review that ran reruns until all pass.
7. **PR** — pushed and opened against the base branch in the repo's format.

When the work has an issue, its status moves with it: to in-progress once the check says `proceed`, to in-review once the PR is open — whichever of the project's own transitions match. A failed or missing transition is reported, never blocking.

In Orca, hand-offs are Orca Tasks started on the worker and reviewer panes, and Orca itself wakes the planner when a pane finishes, stops on an approval, or asks a question. Elsewhere, every hand-off asks the worker or reviewer pane to message the planner pane when it finishes or has a question, so an idle planner wakes up on its own. The planner also watches each hand-off in the background: a pane that goes quiet without reporting — waiting on an approval, or idle while its own background command still runs — is caught and reported.

## Safety rules

- Never boots a tmux/cmux/herdr server or Orca on its own.
- Only drives herdr from inside a herdr pane, and the Herdr app and Orca from inside one of their terminals.
- In Orca, never types a task into another agent's pane; agent work goes through Orca's orchestration.
- Never types over a pane occupied by another program.
- Never answers trust/permission/login dialogs in the delegated session without explicit user authorization.
- Never files a tracker issue without reading it back first, and never files one to cover an issue key that failed to resolve.

## Requirements

- tmux, cmux, herdr, the Herdr desktop app (`hc` and `herdr-app` on PATH), and/or Orca (`orca` on PATH)
- git 2.13 or later — the skills use `git worktree` and `git branch --format`
- Claude Code or Codex with plugin support; `claude` / `codex` CLIs on PATH for those runners
- The issue-or-not choice in `planter:workshop` is a click-to-answer dialog (AskUserQuestion in Claude Code, `request_user_input` in Codex). Codex shows it in Plan mode, or in Default mode once the `default_mode_request_user_input` feature is enabled; otherwise it asks in plain text
- For `planter:workshop`: herdr, the Herdr app, or Orca, and a git repo — plus a Jira or Linear MCP when the work comes from an issue
- For `planter:collab`: a herdr issue workspace (or Herdr app space, or Orca workspace) with planner/worker/reviewer panes, a tracker MCP, and `gh`; the CodeRabbit CLI (`coderabbit`) only if you ask for its review

## Manual verification checklist

- [x] Codex: `codex plugin add planter@planter` installs from the marketplace and all five skills appear in the model prompt
- [x] tmux: delegate to a NEW named session (claude runner, monitored)
- [x] tmux: delegate to an EXISTING session (reused, not recreated)
- [ ] cmux: delegate to a new named workspace
- [x] codex runner end-to-end (verified to the approval/usage-limit checkpoint)
- [x] shell runner: sentinel DONE and FAIL paths
- [x] herdr: split + label a pane, shell sentinel DONE/FAIL, claude and codex via `herdr agent`
- [x] herdr: worktree workspace created from a branch + label, reopened by branch, removed
- [x] Herdr app: `terminal.open` splits the caller's pane right/down with focus given back, shell sentinel via `hc wait --output`, claude and `codex --no-daemon` launched through a login shell, multi-line `hc send --wait`, pane report via `hc send`
- [x] Herdr app: workshop opens a `git worktree` space with planner on the left, reviewer top right, worker below it, roles marked by `planter.role` labels
- [ ] Herdr app: collab end to end
- [x] Orca: split + title a pane with focus kept, shell sentinel by cursor poll, claude and codex started in a split and recognized, task handed over with `orchestration worker-start --terminal`, follow-up via `send --to dispatch:`, wake-up on `worker_done`, on a codex turn end, and on a permission prompt
- [x] Orca: `worktree create --branch` keeps the branch name, an existing branch is reused, removing the checkout closes the workspace
- [ ] Orca: workshop, collab, and sweep end to end
- [x] workshop: worktree workspace opens with planner/worker/reviewer panes in the checkout
- [ ] workshop: base fetched before create, reuse path rebased, default agents started with their model and effort, per-pane override
- [ ] collab: stale issue stopped by planner and reviewer-pane agreement with its status untouched; disagreement goes to the user
- [ ] collab: client issue reproduced in a browser or simulator, screenshots saved next to the plan file and used in the verdict
- [ ] collab: issue moved to in-progress after the `proceed` verdict and in-review after the PR
- [ ] workshop: Linear and Jira lookup, issue creation path
- [ ] fire-and-forget: injection confirmed, no monitoring afterwards
- [ ] collab: plan gated by the reviewer pane, implementation landed from the worker pane, PR opened
- [ ] workshop: epic, story, and task tree filed on Linear and Jira with no implementation detail
- [ ] sweep: stops on an open PR or unpushed commit, keeps a closed PR's branch, removes a squash-merged worktree and branch
- [ ] sweep: without a PR, warns about commits and changes the base branch lacks, and removes them only after that warning is confirmed
- [x] sweep: `git worktree remove` from the main checkout leaves a Claude planner able to keep running commands
- [x] sweep: Herdr app `space.close` from inside the space ends the space and its terminals
- [ ] sweep: `herdr workspace close` from inside the workspace

## License

[MIT](LICENSE)
