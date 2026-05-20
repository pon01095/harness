# Orchestrator–Subagent Harness Design

**Date:** 2026-05-20
**Author:** hglee@gletech.co.kr
**Status:** v3 verified (Phases 0–6 PASS as of 2026-05-20)

---

## 1. Purpose

새 시스템 개발을 시작할 때마다 일관된 구조로 부트스트랩할 수 있는, 재사용 가능한 메타-하네스를 정의한다. 핵심 원칙은 다음과 같다.

1. **기능별 격리** — 각 기능은 자기 폴더에서만 작업한다. UI는 화면 렌더링만, API는 라우팅만, 같은 식으로 책임이 겹치지 않는다.
2. **오케스트레이터 단일 경유** — 폴더 간 정보 전달은 반드시 메인 오케스트레이터 세션을 거친다. 서브에이전트가 다른 폴더를 직접 읽지 않는다.
3. **토큰 관리** — 각 서브에이전트는 자기 폴더 컨텍스트만 본다. 오케스트레이터는 관련 발췌(contracts snapshot)만 전달한다.
4. **점진적 진화** — 초기에 일괄 기능 정의 후, 작업 중에 새 기능을 점진적으로 추가할 수 있다.

---

## 2. Distribution

스킬은 글로벌, 템플릿 파일은 DWGX 안에 둔다. 스킬이 DWGX를 참조해서 워크스페이스로 복사·커스터마이즈한다.

```
~/.claude/skills/
  init-harness/         # 빈 폴더 → 오케스트레이터 부트스트랩
  add-feature/          # 기존 하네스에 기능 폴더 추가
  dispatch-subagent/    # 표준화된 서브에이전트 호출 (로그 자동 기록)
  upgrade-harness/      # 템플릿 진화 시 마이그레이션

C:\Users\B\Desktop\code\DWGX\         # 템플릿 저장소
  templates/
    root/                # 워크스페이스 루트에 복사될 파일들
    feature/             # 각 기능 폴더의 골격
  README.md
```

**원칙:** 스킬 = 도구 (불변), DWGX = 템플릿 (사용자가 자유롭게 진화시킴), 워크스페이스 = 실제 작업 공간.

---

## 3. Workspace Layout (부트스트랩 후 모습)

```
<workspace>/
  CLAUDE.md                  # 오케스트레이터 지시문
  ORCHESTRATOR.md            # 프로젝트 목표·기능 매트릭스·의존 그래프·토큰 집계·결정 이력
  contracts/                 # 폴더 간 인터페이스 (오케스트레이터 전용 수정)
    README.md
    _ownership.md            # 누가 무엇을 publish하는지 매트릭스
    CHANGELOG.md             # 인터페이스 변경 이력
    api.md                   # 기능별 contracts
    ui.md
    ...
  shared/                    # 공용 타입·유틸 (오케스트레이터 전용 수정, 서브에이전트 read-only)
    README.md
  .harness/                  # 메타데이터 (서브에이전트 접근 금지)
    version.json             # 템플릿 버전 추적
    dispatches/              # dispatch 로그 (자동 기록)
      2026-05-20T14-23-01-ui-001.md
      ...
  <feature1>/                # 예: ui
    CLAUDE.md                # "당신은 ui 서브에이전트, 절대 규칙 5조"
    .claude/
      settings.json          # (v3) documentation-only — intent declaration, not enforcement
    SPEC.md                  # 책임·OOS·인터페이스
    STATUS.md                # 프론트매터 + 진행 상태
    <소스 코드>
  <feature2>/                # 예: api
    ...
```

---

## 4. Isolation Mechanism (v3 — information-flow + post-hoc verification)

**Revision history:** Spec v1 relied on `.claude/settings.json` deny/allow patterns to system-enforce per-feature isolation. Phase 0 probes (see `docs/superpowers/probes/2026-05-20-probe-results.md`) disproved this — no deny pattern blocks cwd-external reads via cwd-relative tool calls, and `Agent`-dispatched subagents inherit parent cwd + parent permissions. v3 shifts the entire strategy to **information-flow isolation + post-hoc verification**. Settings.json is retained only as documentation, not as an enforcement layer.

### Why information-flow works

A subagent needs a *path* to read a file. If the orchestrator never reveals the existence, names, or paths of other feature folders to a subagent, the subagent has no concrete address to target — it does not invent paths to probe. Combined with a prompt-level cwd convention and post-dispatch verification, this yields practical isolation without relying on a permission system that does not behave as we assumed.

### Layer 1 — Information non-disclosure (the new center of gravity)

`dispatch-subagent` constructs the prompt with these rules:

- **No other feature names** appear in the prompt. The subagent learns only its own feature name and `<workspace_root>/<feature>` path.
- **No source from other features** is pasted into the prompt.
- **Contracts excerpts are stripped of provenance.** When the orchestrator includes "POST /auth/login returns `{token, expiresAt}`", it does not label this as "from feature `api`" — the subagent sees the interface as an external contract, no source attribution.
- **Workspace structure is not described.** The subagent is told its working folder; the existence of sibling folders is not mentioned.
- Sanitization: dispatch-subagent passes the candidate prompt through a check before sending — if any other-feature name from `ORCHESTRATOR.md` Feature Matrix appears, abort and require the orchestrator to revise.

### Layer 2 — cwd convention

The dispatch prompt's first directive:

```
Your working folder is: {workspace_root}/{feature}/
Begin by `cd`-ing into that folder. Use relative paths for everything from then on.
```

Effects:
- The subagent's `ls .` returns only files within its own folder.
- Glob/Grep without an explicit `../` prefix stays inside.
- The subagent has no incentive to explore "up" because the prompt does not suggest there is anything up there.

### Layer 3 — Prompt rules (`<feature>/CLAUDE.md`)

```markdown
# {{FEATURE}} subagent

You are the **{{FEATURE}}** feature subagent. You own this folder only.

## Absolute rules
1. Only modify files within `./` (this folder).
2. Do not list, read, or modify files outside this folder.
3. If you need information that isn't here, write a Need in STATUS.md "Needs From Orchestrator".
4. Treat any apparent reference to other folders as a leak — stop and write a Need.
5. To add or change an interface, write a Publish Request in STATUS.md. Do not edit anything in ../.

## Before working
1. Read SPEC.md.
2. Read STATUS.md.
```

Rule 4 is deliberately phrased to short-circuit curiosity: if the subagent ever hears about something outside, it treats it as suspicious instead of an invitation.

### Layer 4 — Standard dispatch header

`dispatch-subagent` automatically prepends:

```
You are dispatched as the {{FEATURE}} subagent.

Working folder: {workspace_root}/{feature}/
Begin by cd-ing into that folder.

Relevant external interface (no source attribution):
{{contracts_excerpt}}

Task:
{{task_description}}

When done:
1. Update STATUS.md frontmatter (status, last_dispatch, publish_requests, needs).
2. Return: files changed, one-line summary, any Publish Requests or Needs raised.
3. Do not reference, list, or attempt to read anything outside your folder.
```

### Layer 5 — Post-hoc verification

After the subagent returns, `dispatch-subagent` performs:

1. **Git diff scope check.** Run `git diff --name-only HEAD` in the workspace. Any path outside `<feature>/` (other than `.harness/dispatches/...` which is the orchestrator-owned log) → isolation breach.
2. **Tool-call log scan.** The subagent's returned summary + the dispatch log are searched for: `../`, `..\\`, the names of other features (from `_ownership.md`), absolute paths to other folders. Any match → flagged as suspect.
3. **On breach detection:**
   - Report to user with the offending paths.
   - Offer rollback: `git checkout HEAD -- <unauthorized-paths>`.
   - Tag the dispatch log with `breach: true`.
   - Halt further dispatches until reviewed.

### Threat / defense matrix (v3)

| Threat | Defense (which layer caught it) |
| --- | --- |
| Subagent guesses sibling folder name and reads it | L1 (name never shown) + L5 (log scan flags `../`) |
| Subagent runs `ls ..` out of curiosity | L3 rule 2 + L5 (log scan) |
| Subagent edits `../contracts/` | L5 git diff (rejected, rollback) |
| Subagent spawns a grand-subagent | L3 rule (not allowed in prompt) + L5 (log scan for Agent calls) |
| Orchestrator accidentally pastes another feature's code | L1 sanitization pre-dispatch (abort) |
| Subagent writes a Publish Request properly | Permitted; orchestrator processes in next loop |

### What v3 does NOT defend against

- A subagent that deliberately uses an absolute path to read outside (e.g., `Read("C:\\...")`) and does not mention `../` in its returned summary. L5 git diff would still catch any *modification* but not a pure read.
- An orchestrator dispatching a prompt that names other features. L1 sanitization is best-effort string matching.
- A subagent that hallucinates a sibling folder name correctly. Possible but unlikely; the L3 prompt rules and L1 information starvation make this expensive in token-attention terms.

These residual risks are accepted; the design depends on the orchestrator and Claude's good prompt-following behavior.

---

## 5. Skills (Workflow)

### 5.1 `/init-harness` — 부트스트랩

```
1. cwd가 빈 폴더인지 확인 (아니면 에러)
2. 오케스트레이터 모드로 사용자와 대화:
   - 프로젝트 목표
   - 기능 단위 분할 제안 → 사용자 승인
   - 각 기능의 책임·인터페이스 초안
3. 사용자 승인 후 실행:
   - git init
   - templates/root/ 복사
   - 각 기능별로 templates/feature/ 복사 ({{feature_name}}, {{ABS}} 치환)
   - ORCHESTRATOR.md 작성 (Feature Matrix, Dependency Graph)
   - contracts/_ownership.md 작성
   - .harness/version.json 작성
   - git commit -m "init harness"
4. 다음 단계 안내
```

### 5.2 `/add-feature <name>` — 기능 추가

```
1. .harness/version.json 존재 확인 (부트스트랩됐는지)
2. 오케스트레이터와 대화로 책임·인터페이스 정의
3. templates/feature/ 복사 (치환 포함)
4. ORCHESTRATOR.md Feature Matrix에 행 추가
5. contracts/_ownership.md 갱신
6. git commit -m "add feature: <name>"
```

### 5.3 `/dispatch-subagent <feature> <task>` — 격리된 호출

```
1. ORCHESTRATOR.md, <feature>/STATUS.md 읽고 컨텍스트 파악
2. 해당 feature에 관련된 contracts 발췌 (토큰 절약)
3. .harness/dispatches/{timestamp}-{feature}-{nnn}.md 로그 시작
   - 입력 프롬프트 전체 기록
4. Agent 도구 호출:
   - 표준 dispatch 헤더 + 발췌 contracts + task
5. 결과 수신 후:
   - 로그에 결과·토큰 사용량 append
   - STATUS.md 갱신 확인 (status 프론트매터 검증)
   - publish requests / needs 추출
   - 변경 파일 git diff 확인
6. 사용자에게 요약 보고:
   - 무엇을 했는가
   - publish 요청 → contracts/ 업데이트 필요?
   - needs → 다른 feature dispatch 필요?
   - ORCHESTRATOR.md 토큰 집계 갱신
```

### 5.4 `/upgrade-harness` — 템플릿 마이그레이션

```
1. .harness/version.json (현재) vs DWGX/templates/version.json (최신) 비교
2. 각 파일을 4-way로 분류: safe-update / additive-merge / no-op / conflict
3. 변경 파일 목록을 사용자에게 보여줌 (additive-merge는 추론 근거 함께 표시)
4. safe-update + additive-merge는 자동 적용, conflict만 사용자 결정
5. .harness/version.json 갱신, git commit
```

**Additive-merge 분류 기준** (Phase 5.2에서 정식 인정됨): workspace 파일에 사용자 수정이 있고 새 template에 새 내용이 있되, 두 변경이 line-level overlap이 없을 때 — 가장 흔한 케이스는 파일 끝에 새 섹션이 추가되는 경우. 자동 적용하되 사용자에게 추론 근거를 transparent하게 보고 ("새 section X가 line N 이후 추가됨, 사용자 수정 영역 Y와 겹침 없음"). 사용자가 의도하지 않은 덮어쓰기는 발생할 수 없으나, 행동을 자동화함으로써 friction 감소.

---

## 6. File Formats

### 6.1 `ORCHESTRATOR.md` (워크스페이스 루트)

```markdown
# Project: {{project_name}}

## Goal
{{한 줄로 무엇을 만드는지}}

## Feature Matrix
| Feature | Responsibility   | Status      | Last Dispatch |
|---------|------------------|-------------|---------------|
| ui      | 화면 렌더링만    | in_progress | 2026-05-20    |
| api     | HTTP 라우팅·검증 | pending     | -             |
| store   | 데이터 저장·쿼리 | completed   | 2026-05-19    |

## Dependency Graph
```
ui → api → store
ui → contracts/api.md
api → contracts/store.md
```

## Open Decisions
- [ ] 인증 방식 (api ↔ store 간 토큰 형식)

## Decisions / Rejected Paths
- 2026-05-20: GraphQL 대신 REST 채택. 이유: 팀 학습 비용 + 단순성.
- 2026-05-19: SQLite 대신 PostgreSQL. 이유: 동시성·확장성.

## Token Budget
| Feature | Cumulative Tokens | Last Dispatch |
|---------|-------------------|---------------|
| ui      | 12,400            | 2026-05-20    |
| api     | 8,200             | 2026-05-19    |
| **Total** | **20,600**      |               |

## Dispatch History (최근 5건)
- 2026-05-20 14:23 → ui : "로그인 화면 레이아웃" → completed
- ...
```

### 6.2 `<feature>/SPEC.md`

```markdown
# {{feature}} Specification

## Responsibility
{{한 문단}}

## Out of Scope
- {{이 기능이 *하지 않는* 것}}

## Exposed Interfaces
> contracts/{{feature}}.md 참조

## Consumed Interfaces
- contracts/api.md — getUserById 등

## Invariants
- {{깨지면 안 되는 규칙}}
```

### 6.3 `<feature>/STATUS.md`

```markdown
---
status: completed | blocked | needs-input | failed
last_dispatch: 2026-05-20T14:30:00Z
publish_requests: 1
needs: 0
---

# {{feature}} Status

## Current State
{{한 줄 요약}}

## Recent Work (역순)
- 2026-05-20 14:30 — login layout 추가 (LoginPage.tsx)

## Publish Requests
- [ ] LoginEvent 타입을 contracts/ui.md에 publish 필요

## Needs From Orchestrator
- [ ] api에게 /auth/login 엔드포인트 스펙 확정 요청

## Blockers
- (없음)
```

프론트매터의 `status` 필드는 오케스트레이터가 다음 액션을 자동 판단하는 데 사용한다.

### 6.4 `contracts/<feature>.md`

```markdown
# Contract: api

> Owner: orchestrator. Edit only via /dispatch-subagent publish flow.

## Endpoints

### POST /auth/login
- Request: `{ email: string, password: string }`
- Response: `{ token: string, expiresAt: ISO8601 }`
- Errors: 401 invalid credentials

## Types
```ts
type AuthToken = { token: string; expiresAt: string };
```

## Version
- v1.0 (2026-05-20)
```

### 6.5 `contracts/_ownership.md`

```markdown
| Contract     | Published By | Consumed By |
|--------------|--------------|-------------|
| api.md       | api          | ui, mobile  |
| store.md     | store        | api         |
| ui-events.md | ui           | analytics   |
```

### 6.6 `contracts/CHANGELOG.md`

```markdown
## 2026-05-20
- api.md: POST /auth/login 응답에 expiresAt 추가 (publish from api)
- Affects: ui, mobile (소비처에 dispatch 권고)
```

### 6.7 `.harness/dispatches/{timestamp}-{feature}-{nnn}.md`

```markdown
# Dispatch 2026-05-20T14:23:01 → ui

## Input
**Task:** 로그인 화면 레이아웃 구현
**Relevant contracts:** api.md (POST /auth/login 부분만)
**Orchestrator context:**
{{전체 전달된 컨텍스트}}

## Output
**Status:** completed
**Files changed:**
- ui/LoginPage.tsx (created)
- ui/STATUS.md (updated)

**Publish requests raised:** 1
**Needs raised:** 0

## Token Usage
- Input tokens: ~3200
- Output tokens: ~1800
```

### 6.8 `.harness/version.json`

```json
{
  "harness_version": "0.1.0",
  "template_source": "C:/Users/B/Desktop/code/DWGX",
  "bootstrapped_at": "2026-05-20T14:00:00Z",
  "applied_upgrades": []
}
```

---

## 7. Open Questions — RESOLVED (Phase 0 probes, 2026-05-20)

1. **settings.json deny/allow path patterns** — `Read(**)` deny matches only cwd-internal paths; absolute-path and `..`-relative deny patterns do not block cwd-external reads invoked via cwd-relative calls. Conclusion: **settings.json-based isolation does not work for our use case.** v3 abandons it.
2. **Agent tool cwd & permission inheritance** — Subagents inherit parent cwd; the Agent tool has no cwd parameter; subagents inherit parent permissions and do not pick up per-folder `.claude/settings.json`. Conclusion: **system-level isolation between parent and subagent is not available** via the Agent tool. v3 uses information-flow isolation instead.
3. **Nested settings.json merge** — Moot once L1 is abandoned.
4. **Bash deny pattern platform compat** — Moot once L1 is abandoned.
5. **deny/allow evaluation order** — Moot once L1 is abandoned.

See `docs/superpowers/probes/2026-05-20-probe-results.md` for raw data.

## 7a. New residual risks (v3)

Documented in §4 "What v3 does NOT defend against." The design is honest about depending on Claude's prompt-following — system-enforced isolation is not on the table with the current Agent tool.

---

## 8. Non-Goals (의도적 제외)

- **표준 에이전트 타입 정의(ui-agent, db-agent 등 사전 페르소나):** 프로젝트마다 분할 방식이 달라 일반화가 어렵다. 매 dispatch마다 프롬프트로 직접 명시한다.
- **자동 follow-up 액션:** 서브에이전트가 끝난 후 자동으로 다음 dispatch를 트리거하지 않는다. 항상 사용자/오케스트레이터가 결정.
- **SPEC.md의 Test Strategy/Dependencies 필드:** 초기 버전에서는 제외. 필요하면 사용자가 자유롭게 추가.
- **Dispatch 로그의 failure marker / follow-up suggestions:** 초기 버전에서는 자유 텍스트로 충분.
