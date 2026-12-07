# planter 🌱

[English](README.md) · **한국어**

<p align="center">
  <img width="300" alt="Image" src="https://github.com/user-attachments/assets/f3cb41ee-ff64-4245-aa73-6812caca2ae2" />
</p>

Claude Code나 Codex 세션의 작업을 이름이 지정된 **tmux**, **cmux**, **herdr**(터미널 앱 또는 Herdr 데스크탑 앱), **Orca** 세션에 위임합니다 —
세션을 찾거나 새로 만들고, 그 안에서 `claude`(기본), `codex`, 또는 일반 셸을
실행한 뒤, 화면을 모니터링하고 결과를 다시 보고합니다.

herdr, Herdr 앱, Orca에서는 작업을 시작하는 것도 합니다. Jira나 Linear 이슈를 주면 worktree를 열고,
workspace 이름을 이슈로 붙이고, planner·worker·reviewer pane을 worktree 안에
만들고 각 pane에 에이전트까지 띄워 둡니다.

## 설치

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

두 쪽 모두 같은 스킬이 올라옵니다. 설치 후에는 새 세션을 시작하세요.

## 스킬

| 스킬 | 역할 |
|---|---|
| `planter:tenant` | 진입점: tmux/cmux/herdr/Herdr 앱/Orca를 감지하고, 지정된 이름의 세션을 찾거나 만들어 적절한 러너로 연결 |
| `planter:tenant-claude` | 작업을 `claude` CLI로 실행 (기본 러너) |
| `planter:tenant-codex` | 작업을 `codex` CLI로 실행 |
| `planter:tenant-shell` | 완료 감지를 위한 센티넬과 함께 일반 셸 명령을 실행 |
| `planter:workshop` | herdr·Herdr 앱·Orca 전용: Jira/Linear 이슈를 받거나, 만들거나, 이슈 없이 진행하거나 해서 worktree를 열고, workspace 이름을 작업 이름으로 바꾸고, planner/worker/reviewer pane을 배치하고 각각 에이전트를 띄우고, 작업이 띄울 모든 것에 저장소와 브랜치에서 딴 작업 이름을 붙임 |
| `planter:collab` | herdr·Herdr 앱·Orca 전용, planner pane에서: 이슈가 아직 필요한지 reviewer pane과 확인하고, 분석해 계획을 쓰고, reviewer pane의 승인을 받고, worker pane에 구현을 맡기고(pane들은 Docker·시뮬레이터·브라우저를 작업 이름이 붙은 전용 인스턴스로 띄웁니다), reviewer pane 지적(요청하면 CodeRabbit 지적도)을 분류한 뒤 PR을 엽니다. 그 사이 이슈 상태도 단계에 맞게 옮깁니다. planner는 코드를 쓰지 않습니다 |
| `planter:sweep` | herdr·Herdr 앱·Orca 전용, 끝난 작업의 planner pane에서: 후속 이슈와 스펙 수정을 마무리하고, 그 작업 이름이 붙은 Docker 컨테이너, 시뮬레이터와 워크트리, 브랜치를 지운 뒤 마지막에 workspace를 닫습니다 |

## 사용법

Claude Code나 Codex에게 이렇게 요청하면 됩니다:

- "**build** 세션에서 테스트 돌려줘"
- "**deploy**라는 세션을 만들고 거기서 claude로 lint 에러 고쳐줘"
- "`npm run build`를 build 세션에 일반 셸 명령으로 위임해줘"
- "이건 codex로 해줘"
- "보내기만 하고 신경 쓰지 마 (fire and forget)"
- "ABC-123 작업 시작해줘" — `feat/ABC-123-…` worktree를 열고 workspace 이름을 이슈로 붙입니다
- "ABC-123 작업 시작해줘, reviewer는 claude effort high로" — pane 하나의 기본 에이전트를 바꿉니다
- "이슈 만들고 거기서 작업 시작할 자리 만들어줘"
- "이슈는 됐고 worktree만 열어줘"
- "ABC-123 끝까지 진행해줘" — planner pane에서: 필요성 확인, 계획, reviewer pane 승인, worker pane 구현, 2중 diff 리뷰, PR

## 동작 방식

1. **감지(Detect)** — `$TMUX` / `$CMUX_WORKSPACE_ID` / `$HERDR_ENV` / `$ORCA_TERMINAL_HANDLE` / 실행 중인 서버 탐지로 백엔드를 고릅니다. 아무것도 가정하지 않습니다.
2. **해석(Resolve)** — 지정한 이름의 세션/워크스페이스가 있으면 재사용하고, 없으면 만들어서 이름을 붙입니다.
3. **확인(Inspect)** — 키 입력을 보내기 전에 대상 화면을 먼저 캡처합니다. 사용 중인 창(pane)은 절대 덮어쓰지 않습니다.
4. **실행(Run)** — 러너가 claude/codex를 띄우거나, 센티넬로 감싼 셸 명령을 주입합니다.
5. **모니터링(Monitor)** — 완료 신호가 뜨고 출력이 안정될 때까지 화면을 폴링한 뒤 결과를 요약합니다. herdr와 Herdr 앱에서는 화면 폴링 대신 각자 알려주는 에이전트 상태(`idle`/`working`/`blocked`)를 씁니다. Orca에서는 작업을 Orca Task로 넘기고(`orca orchestration worker-start`를 보이는 pane에 대고 실행), 턴이 끝나거나 확인 창에서 멈추면 Orca가 알려 줍니다. fire-and-forget이면 이 단계를 건너뜁니다.

### 작업 시작하기 (herdr·Herdr 앱·Orca 전용)

1. **이슈 확인** — 연결된 트래커 MCP에서 키를 찾고, 못 찾으면 거기서 멈춥니다. 키가 없으면 이슈를 만들지(무엇을 만들지 먼저 읽어 드립니다), 이슈 없이 진행할지 물어봅니다.
2. **이름 정하기** — 브랜치는 그 저장소의 최근 브랜치 모양을 따르고, 기준 브랜치는 `origin/HEAD`에서 가져옵니다(`main`으로 단정하지 않습니다).
3. **열기** — 먼저 `git fetch origin`으로 기준 브랜치를 최신으로 맞춘 뒤, `herdr worktree create` 한 번으로 체크아웃과 workspace, 이름이 함께 만들어집니다. Orca에서는 `orca worktree create --branch`가 같은 일을 하며 체크아웃은 Orca의 workspace 폴더에 생깁니다. Herdr 앱에서는 `git worktree add`로 같은 `~/.herdr/worktrees/` 경로에 체크아웃을 만들고 `herdr-app`으로 스페이스를 엽니다. 이미 있으면 다시 만들지 않고 재사용하며, 원래 있던 브랜치는 최신 기준 브랜치 위로 리베이스합니다(에이전트가 작업 중이거나, 커밋 안 된 변경이 있거나, 충돌이 나면 멈추고 알립니다. origin에 이미 올라간 브랜치는 동의를 받은 뒤에만 리베이스합니다).
4. **pane 배치** — planner·worker·reviewer를 worktree 안에 만듭니다.
5. **에이전트 시작** — 각 pane에 에이전트를 띄워 대기시킵니다. 기본값은 planner claude Opus effort high, worker claude Opus effort medium, reviewer codex 최신 Sol 모델 effort medium이고, 요청할 때 pane별로 종류·모델·effort를 다르게 지정할 수 있습니다("reviewer는 claude effort high로", "worker는 sonnet으로"). 프로파일은 실행한 쪽의 것을 그대로 씁니다(`CLAUDE_CONFIG_DIR`, `CODEX_HOME`).

### 이슈를 PR까지 끌고 가기 (herdr·Herdr 앱·Orca 전용)

1. **확인** — 이슈 본문·부모·연결 이슈·댓글을 최신 기준 브랜치의 코드·이력·PR과 비교해 아직 필요한 작업인지 봅니다. 웹·앱 클라이언트 이슈면 planner가 띄울 수 있는 클라이언트(브라우저, iOS 시뮬레이터, Android 에뮬레이터)로 직접 확인하고, 화면이 근거일 때는 스크린샷을 남깁니다. 띄우거나 재현하지 못했으면 그 사실도 적습니다. reviewer pane도 따로 확인합니다. 둘 다 `proceed`면 계속하고, 둘 다 `stop`이면 근거와 함께 멈추고, 한 번 더 주고받아도 의견이 다르면 사용자에게 묻습니다.
2. **분석** — 고칠 코드를 찾고, 검증 명령·커밋 규칙·리뷰 계약·PR 형식은 저장소 문서에서 가져옵니다.
3. **계획** — 모호한 점은 먼저 근거(저장소 문서, 문서가 가리키는 참조 구현)에서 찾고, 번호 붙은 검증 항목이 있는 계획 파일을 저장소 밖에 씁니다.
4. **게이트** — reviewer pane이 `approved`라고 답해야 위임합니다. `conditional`이면 계획을 고쳐 다시 보냅니다.
5. **위임** — worker pane이 구현하고 커밋합니다. 이후 수정 라운드도 전부 worker pane으로 가며, planner pane 안의 서브에이전트로 대신하지 않습니다.
6. **리뷰** — reviewer pane은 항상, CodeRabbit CLI는 요청할 때만 기준 브랜치 대비 리뷰합니다. planner가 분류하고 worker가 고치고, 돌렸던 리뷰가 모두 통과할 때까지 다시 돌립니다.
7. **PR** — push 하고 저장소 형식에 맞춰 기준 브랜치 대상 PR을 엽니다.

이슈가 있는 작업이면 이슈 상태도 함께 옮깁니다. 확인 결과가 `proceed`면 진행 중으로, PR을 연 뒤 리뷰 중으로 — 프로젝트에 실제로 있는 전환 중 맞는 것을 고릅니다. 전환이 없거나 실패하면 알리고 흐름은 계속합니다.

Orca에서는 worker·reviewer pane에 Orca Task로 일을 넘기고, pane이 끝나거나 승인 창에서 멈추거나 질문하면 Orca가 planner를 깨웁니다. 그 밖에서는 worker·reviewer pane에 일을 넘길 때마다, 끝나거나 질문이 생기면 planner pane에 메시지를 보내라고 함께 지시합니다. 그래서 입력 대기 중인 planner가 스스로 깨어납니다. planner는 넘긴 일을 백그라운드로 지켜보기도 해서, 알림 없이 멈춘 pane(승인 대기, 또는 자기 백그라운드 명령이 아직 도는 채로 idle)을 잡아 알립니다.

## 안전 규칙

- tmux/cmux/herdr 서버나 Orca를 스스로 부팅하지 않습니다.
- herdr는 herdr pane 안에서, Herdr 앱과 Orca는 그 앱의 터미널 안에서 실행될 때만 조작합니다.
- Orca에서는 다른 에이전트의 pane에 작업을 직접 타이핑하지 않습니다. 에이전트 작업은 Orca 오케스트레이션으로 넘깁니다.
- 다른 프로그램이 점유 중인 창 위에 타이핑하지 않습니다.
- 사용자의 명시적 허가 없이는 위임된 세션의 신뢰/권한/로그인 대화상자에 응답하지 않습니다.
- 이슈를 만들 때는 내용을 먼저 확인받고, 조회에 실패한 키를 새 이슈로 대신하지 않습니다.

## 요구 사항

- tmux, cmux, herdr, Herdr 데스크탑 앱(`hc`, `herdr-app`이 PATH에 있어야 함), Orca(`orca`가 PATH에 있어야 함) 중 하나 이상
- git 2.13 이상 — 스킬이 `git worktree`와 `git branch --format`을 씁니다
- 플러그인을 지원하는 Claude Code 또는 Codex, 해당 러너를 쓰려면 PATH에 `claude` / `codex` CLI
- `planter:workshop`의 "이슈를 만들지, 없이 갈지" 질문은 클릭으로 답하는 대화상자로 뜹니다(Claude Code는 AskUserQuestion, Codex는 `request_user_input`). Codex는 Plan 모드에서, 또는 Default 모드에서 `default_mode_request_user_input` 기능을 켜면 대화상자로 보여 주고, 아니면 글로 묻습니다
- `planter:workshop`를 쓰려면 herdr, Herdr 앱, Orca 중 하나, 그리고 git 저장소. 이슈에서 시작할 때는 연결된 Jira 또는 Linear MCP도 필요합니다
- `planter:collab`을 쓰려면 planner/worker/reviewer pane이 있는 herdr 이슈 workspace(또는 Herdr 앱 스페이스, Orca workspace), 트래커 MCP, `gh`. CodeRabbit CLI(`coderabbit`)는 그 리뷰를 요청할 때만 필요합니다

## 기여하기

이 저장소의 `main` 브랜치는 보호되어 있습니다. 직접 push할 수 없으며, 변경은 Pull Request로만 반영됩니다.

1. 저장소를 fork 하거나(외부 기여자) 새 브랜치를 만듭니다.
2. 변경 사항을 커밋하고 브랜치를 push합니다.
3. `main`을 대상으로 Pull Request를 엽니다.
4. 코드 오너(@janek-moon)의 승인 1개를 받아야 merge할 수 있습니다.

> 참고: GitHub 정책상 본인이 연 PR은 본인이 승인할 수 없습니다. 저장소 소유자는 관리자 권한으로 merge할 수 있습니다.

## 라이선스

[MIT](LICENSE)
