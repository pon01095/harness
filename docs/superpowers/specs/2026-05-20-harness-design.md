# Orchestrator–Subagent Harness Design

**Date:** 2026-05-20
**Author:** hglee@gletech.co.kr
**Status:** Draft for user review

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
      settings.json          # Read/Edit/Bash/Agent deny 규칙 (절대경로 치환)
    SPEC.md                  # 책임·OOS·인터페이스
    STATUS.md                # 프론트매터 + 진행 상태
    <소스 코드>
  <feature2>/                # 예: api
    ...
```

---

## 4. Isolation Mechanism (3-Layer)

### Layer 1 — Permissions (`<feature>/.claude/settings.json`)

```json
{
  "permissions": {
    "deny": [
      "Read(**)", "Edit(**)", "Write(**)",
      "Glob(**)", "Grep(**)",
      "Bash(cd:*)", "Bash(cat:*)", "Bash(ls:*)",
      "Bash(rm:*)", "Bash(mv:*)", "Bash(cp:*)",
      "Bash(type:*)", "Bash(Get-Content:*)", "Bash(Get-ChildItem:*)",
      "Agent(*)"
    ],
    "allow": [
      "Read({{ABS}}/<feature>/**)",
      "Edit({{ABS}}/<feature>/**)",
      "Write({{ABS}}/<feature>/**)",
      "Read({{ABS}}/shared/**)",
      "Read({{ABS}}/contracts/**)",
      "Bash(npm test:*)", "Bash(npm run lint:*)"
    ]
  }
}
```

- `{{ABS}}`는 init 시 워크스페이스 절대경로로 치환된다. 상대경로의 해석 모호성을 제거하기 위함.
- `Agent(*)` deny로 서브에이전트는 손자 에이전트를 spawn할 수 없다. 단일 레벨 dispatch 강제.
- Bash deny 패턴이 길어지지만, 빠뜨리면 다른 deny가 모두 우회 가능하므로 필수.

### Layer 2 — Prompt Rules (`<feature>/CLAUDE.md`)

각 기능 폴더의 CLAUDE.md에 5개 절대 규칙을 둔다.

```markdown
# {{feature_name}} 서브에이전트

당신은 {{feature_name}} 기능 전담 서브에이전트입니다.

## 절대 규칙
1. 이 폴더(`./`) 안에서만 코드를 수정합니다.
2. 다른 기능 폴더(`../<other-feature>/`)는 읽지도, 수정하지도 않습니다.
3. 다른 기능의 정보가 필요하면 STATUS.md의 "Needs From Orchestrator" 섹션에 적습니다.
4. `../shared/`, `../contracts/`는 read-only로만 참조합니다.
5. 새 인터페이스가 필요하면 STATUS.md의 "Publish Requests" 섹션에 적습니다 — contracts/는 직접 수정하지 않습니다.

## 작업 시작 전
SPEC.md와 STATUS.md를 먼저 읽으세요.
```

### Layer 3 — Dispatch Header (`dispatch-subagent` 스킬이 자동 부착)

```
당신은 {{feature_name}} 서브에이전트로 dispatch되었습니다.

작업 디렉토리: {workspace_root}/{feature_name}/
이 외 폴더는 권한으로 차단되어 있고, 접근하려고 시도해서도 안 됩니다.

관련 contracts 발췌:
{{relevant_contracts_excerpt}}

오케스트레이터 컨텍스트:
{{orchestrator_context}}

수행할 작업:
{{task_description}}

완료 시:
1. STATUS.md를 갱신하세요 (프론트매터의 status 필드 포함)
2. 변경된 파일과 한 줄 요약을 반환하세요
3. 다른 기능에서 필요한 변경이 있으면 STATUS.md의 publish requests에 적으세요
```

### 격리 위협과 방어 매트릭스

| 위협                                           | 방어             |
| ---------------------------------------------- | ---------------- |
| 호기심에 다른 폴더 Glob/Grep                   | settings.json deny |
| Bash로 cat ../other/file.ts                    | Bash deny 패턴   |
| 사용자가 직접 다른 폴더 정보 알려줌            | CLAUDE.md 규칙   |
| contracts/ 직접 수정 시도                      | settings.json allow에 Edit 제외 |
| 손자 에이전트 spawn                            | Agent(*) deny    |
| 오케스트레이터가 dispatch 헤더 까먹음          | dispatch-subagent 스킬이 자동 부착 |
| 상대경로 해석 모호                             | 절대경로 치환    |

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
2. 변경 파일 목록을 사용자에게 보여줌
3. 사용자가 적용할 변경 선택
4. 충돌하는 사용자 수정은 3-way merge로 보존
5. .harness/version.json 갱신, git commit
```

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

## 7. Open Questions (구현 시점에 검증·결정 필요)

1. **settings.json의 상대경로 vs 절대경로 동작** — Claude Code가 `Read(../**)`를 어느 위치 기준으로 해석하는지 검증 필요. 모호하면 init 시점에 모두 절대경로로 치환하는 것으로 확정 (이미 그렇게 설계).
2. **Agent 도구의 cwd 처리** — 서브에이전트가 spawn될 때 cwd가 부모와 동일한지, 별도 지정 가능한지 검증 필요. 만약 cwd가 부모 기준이면 dispatch 프롬프트에서 작업 폴더를 명시적으로 안내해야 함.
3. **settings.json 병합 규칙** — 워크스페이스 루트의 `.claude/settings.json`과 각 기능 폴더의 `.claude/settings.json`이 어떻게 병합되는지 검증 필요. 자식 폴더 설정이 dispatch된 서브에이전트에게 실제로 적용되는지가 핵심.
4. **Bash deny 패턴 플랫폼 호환성** — Windows(PowerShell)에서 `Get-Content`, `Get-ChildItem`이 cat/ls 우회 경로가 됨. POSIX Bash와 PowerShell 양쪽 deny 패턴이 모두 필요. 4-1의 예시는 양쪽을 포함했으나, 실제 패턴 매칭 동작은 검증 필요.
5. **`Read(**)` 전체 deny + 절대경로 allow의 순서** — Claude Code의 권한 평가 순서가 deny-then-allow인지, allow가 우선인지에 따라 동작 달라짐. 검증 후 패턴 조정.

위 5개는 구현 단계 첫 task로 검증한다 (Phase 0: Probe).

---

## 8. Non-Goals (의도적 제외)

- **표준 에이전트 타입 정의(ui-agent, db-agent 등 사전 페르소나):** 프로젝트마다 분할 방식이 달라 일반화가 어렵다. 매 dispatch마다 프롬프트로 직접 명시한다.
- **자동 follow-up 액션:** 서브에이전트가 끝난 후 자동으로 다음 dispatch를 트리거하지 않는다. 항상 사용자/오케스트레이터가 결정.
- **SPEC.md의 Test Strategy/Dependencies 필드:** 초기 버전에서는 제외. 필요하면 사용자가 자유롭게 추가.
- **Dispatch 로그의 failure marker / follow-up suggestions:** 초기 버전에서는 자유 텍스트로 충분.
