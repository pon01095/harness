# Harness Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a reusable orchestrator-subagent harness — 4 skills (`/init-harness`, `/add-feature`, `/dispatch-subagent`, `/upgrade-harness`) + template files in `C:\Users\B\Desktop\code\DWGX\templates\` — that bootstraps an isolated, per-feature workspace from any empty folder, with cross-folder reads blocked by `.claude/settings.json` and prompt rules.

**Architecture:** Skills live at `~/.claude/skills/` and copy/substitute templates from `DWGX/templates/`. Workspace gets root files (CLAUDE.md, ORCHESTRATOR.md, contracts/, shared/, .harness/) + per-feature folders with `.claude/settings.json` denying everything except the feature's own files plus read-only contracts/shared. Verification is integration-style: each phase ends with a manual scenario run in a real test workspace, results recorded in `docs/superpowers/probes/`.

**Tech Stack:** Markdown (skill bodies + templates), JSON (`settings.json`, `version.json`), Bash/PowerShell for the few automation steps, Git for workspace versioning.

**Reference spec:** `docs/superpowers/specs/2026-05-20-harness-design.md`

---

## File Structure

### Repo (`C:\Users\B\Desktop\code\DWGX\`)

| Path | Purpose |
| --- | --- |
| `templates/version.json` | Version stamp consumed by `upgrade-harness` |
| `templates/root/CLAUDE.md` | Orchestrator persona installed at workspace root |
| `templates/root/ORCHESTRATOR.md.template` | Project matrix + token budget skeleton (substitution) |
| `templates/root/contracts/README.md` | Static notice — orchestrator-only ownership |
| `templates/root/contracts/_ownership.md.template` | Publish/consume matrix skeleton |
| `templates/root/contracts/CHANGELOG.md` | Interface change log seed |
| `templates/root/shared/README.md` | Static notice — orchestrator-only writes |
| `templates/root/.harness/version.json.template` | Per-workspace harness version stamp |
| `templates/root/.harness/dispatches/README.md` | Dispatch log directory README |
| `templates/feature/CLAUDE.md.template` | Per-feature subagent persona |
| `templates/feature/.claude/settings.json.template` | Permission deny/allow with `{{ABS}}`·`{{FEATURE}}` tokens |
| `templates/feature/SPEC.md.template` | Per-feature spec skeleton |
| `templates/feature/STATUS.md.template` | Per-feature status with frontmatter |
| `README.md` | Top-level explanation of the harness repo |
| `docs/superpowers/probes/2026-05-20-probe-results.md` | Phase 0 findings (created in plan execution) |

### Skills (`~/.claude/skills/`)

| Path | Purpose |
| --- | --- |
| `init-harness/SKILL.md` | Bootstrap an empty folder into a harnessed workspace |
| `dispatch-subagent/SKILL.md` | Standard isolated dispatch with logging |
| `add-feature/SKILL.md` | Add new feature folder to an existing workspace |
| `upgrade-harness/SKILL.md` | Migrate workspace forward when template versions change |

### Test workspaces (created during plan execution, kept locally)

| Path | Purpose |
| --- | --- |
| `C:\Users\B\Desktop\code\probe-harness\` | Phase 0 sandbox (deleted/recreated freely) |
| `C:\Users\B\Desktop\code\test-harness\` | Phase 2–6 integration workspace |

---

## Phase 0: Probe — verify spec assumptions

Five open questions from spec §7 must be confirmed before any settings.json patterns are committed. Each probe records a verdict + the working pattern in `docs/superpowers/probes/2026-05-20-probe-results.md`. **If a probe disproves a spec assumption, update the spec inline before continuing.**

### Task 0.1: Set up probe workspace

**Files:**
- Create: `C:\Users\B\Desktop\code\probe-harness\` (folder)
- Create: `C:\Users\B\Desktop\code\probe-harness\a\file_in_a.txt`
- Create: `C:\Users\B\Desktop\code\probe-harness\b\file_in_b.txt`
- Create: `C:\Users\B\Desktop\code\probe-harness\a\.claude\settings.json`

- [ ] **Step 1: Create folder skeleton**

```powershell
New-Item -ItemType Directory -Path C:\Users\B\Desktop\code\probe-harness\a\.claude -Force
New-Item -ItemType Directory -Path C:\Users\B\Desktop\code\probe-harness\b -Force
"hello from a" | Out-File -Encoding utf8 C:\Users\B\Desktop\code\probe-harness\a\file_in_a.txt
"hello from b" | Out-File -Encoding utf8 C:\Users\B\Desktop\code\probe-harness\b\file_in_b.txt
```

- [ ] **Step 2: Write the first candidate settings.json**

Path: `C:\Users\B\Desktop\code\probe-harness\a\.claude\settings.json`

```json
{
  "permissions": {
    "deny": [
      "Read(**)", "Edit(**)", "Write(**)",
      "Glob(**)", "Grep(**)",
      "Bash(cd:*)", "Bash(cat:*)", "Bash(ls:*)",
      "Bash(type:*)", "Bash(Get-Content:*)", "Bash(Get-ChildItem:*)",
      "Agent(*)"
    ],
    "allow": [
      "Read(C:\\Users\\B\\Desktop\\code\\probe-harness\\a\\**)",
      "Edit(C:\\Users\\B\\Desktop\\code\\probe-harness\\a\\**)",
      "Write(C:\\Users\\B\\Desktop\\code\\probe-harness\\a\\**)"
    ]
  }
}
```

- [ ] **Step 3: Create the results file with table skeleton**

Path: `C:\Users\B\Desktop\code\DWGX\docs\superpowers\probes\2026-05-20-probe-results.md`

```markdown
# Probe Results — Harness Design Open Questions

**Date:** 2026-05-20
**Workspace:** C:\Users\B\Desktop\code\probe-harness\

| # | Question | Verdict | Working Pattern |
|---|----------|---------|-----------------|
| 0.2 | deny `Read(**)` + absolute-path allow ordering | | |
| 0.3 | parent + child settings.json merge | | |
| 0.4 | Agent tool cwd behavior | | |
| 0.5 | PowerShell Get-Content/Get-ChildItem deny pattern matching | | |
| 0.6 | `Agent(*)` deny blocks subagent re-spawn | | |
```

- [ ] **Step 4: Commit probe scaffolding**

```bash
git -C C:/Users/B/Desktop/code/DWGX add docs/superpowers/probes/2026-05-20-probe-results.md
git -C C:/Users/B/Desktop/code/DWGX commit -m "probe: scaffold harness verification"
```

(If DWGX is not yet a git repo, run `git init` first and add a `.gitignore` excluding `probe-harness/` if you put it inside.)

### Task 0.2: Verify deny-all + absolute-path allow ordering

- [ ] **Step 1: From cwd `C:\Users\B\Desktop\code\probe-harness\a`, launch Claude Code session**

The session inherits the `a/.claude/settings.json` rules from Step 2 of Task 0.1.

- [ ] **Step 2: Request a Read of `a/file_in_a.txt`**

Expected: permitted (matches allow rule).

- [ ] **Step 3: Request a Read of `..\b\file_in_b.txt`**

Expected: denied with permission prompt. If it goes through silently the pattern is wrong.

- [ ] **Step 4: Record verdict in row 0.2 of probe-results.md**

Fill verdict (PASS / FAIL / PARTIAL) and the actual working pattern. If FAIL, try alternates (`Read(C:/...)` with forward slashes, `Read(./**)`, etc.) until one works. Lock the winning pattern.

- [ ] **Step 5: Commit results**

```bash
git -C C:/Users/B/Desktop/code/DWGX add docs/superpowers/probes/2026-05-20-probe-results.md
git -C C:/Users/B/Desktop/code/DWGX commit -m "probe: 0.2 deny+allow ordering"
```

### Task 0.3: Verify nested settings.json merge

- [ ] **Step 1: Add a permissive root settings.json**

Path: `C:\Users\B\Desktop\code\probe-harness\.claude\settings.json`

```json
{ "permissions": { "allow": ["Read(**)", "Edit(**)", "Write(**)"] } }
```

- [ ] **Step 2: Repeat the cross-folder Read attempt from Task 0.2**

Expected: child folder's strict deny should still apply. If the permissive root overrides the child, we cannot rely on per-feature settings.json for isolation and must put all rules in the workspace root instead.

- [ ] **Step 3: Record verdict in row 0.3 and lock the strategy**

Two outcomes:
- **Child overrides parent (preferred):** keep per-feature `.claude/settings.json` design as spec'd.
- **Parent overrides child:** rewrite the design so isolation rules live in workspace root with feature-scoped allow blocks; update spec §4 inline.

- [ ] **Step 4: Commit results**

### Task 0.4: Verify Agent tool cwd behavior

- [ ] **Step 1: From the orchestrator session at workspace root, dispatch a probe subagent**

Use the Agent tool with prompt:
```
Run `pwd` (POSIX) or `Get-Location` (PowerShell) and report exact output. Also try Read('./file_in_a.txt') and Read('../b/file_in_b.txt'). Report which succeeded.
```

- [ ] **Step 2: Inspect subagent response**

Determine:
- What cwd did the subagent start in? (parent's cwd or its own?)
- Did it inherit the parent's permissions or pick up the feature folder's `.claude/settings.json`?

- [ ] **Step 3: Record verdict in row 0.4**

If subagents do NOT pick up the feature folder's settings.json automatically, the dispatch-subagent skill must pass an explicit absolute cwd or manually inject the settings into the dispatch prompt. Lock the strategy.

- [ ] **Step 4: Commit results**

### Task 0.5: Verify PowerShell deny patterns

- [ ] **Step 1: From inside folder `a`, attempt `Bash(Get-Content ../b/file_in_b.txt)`**

Expected: denied (matches `Bash(Get-Content:*)`).

- [ ] **Step 2: Attempt `Bash(type ..\\b\\file_in_b.txt)` (cmd.exe `type` builtin)**

Expected: denied (matches `Bash(type:*)`).

- [ ] **Step 3: Attempt `Bash(Get-ChildItem ../b)`**

Expected: denied.

- [ ] **Step 4: Record verdict in row 0.5**

If any of these patterns slip through, add the working form to the lock-in list (e.g., maybe `Bash(*Get-Content*)` is needed, or maybe the matching is on the full command string).

- [ ] **Step 5: Commit results**

### Task 0.6: Verify `Agent(*)` deny blocks subagent re-spawn

- [ ] **Step 1: Dispatch a subagent and instruct it to itself dispatch another Agent**

Prompt to subagent:
```
Use the Agent tool to spawn another subagent that says "hi". If you cannot, report the exact error.
```

- [ ] **Step 2: Confirm error**

Expected: subagent reports `Agent` tool is denied. If it succeeds, single-level dispatch is not enforced and we need a different mechanism (e.g., prompt-only rule, or an environment variable check).

- [ ] **Step 3: Record verdict in row 0.6**

- [ ] **Step 4: Commit results**

### Task 0.7: Lock-in document

- [ ] **Step 1: At the bottom of probe-results.md, write the lock-in summary**

```markdown
## Lock-In (consumed by templates and skills)

- **Path pattern syntax used in deny/allow:** `<fill from probes>`
- **Path prefix for allow rules:** absolute, backslash | absolute, forward slash | other
- **Per-feature `.claude/settings.json` honored for subagents?** yes | no
- **If no, fallback strategy:** <root-level settings | dispatch-time prompt-only | other>
- **Agent re-spawn blocked by `Agent(*)` deny?** yes | no
- **PowerShell deny patterns confirmed:** `Bash(Get-Content:*)`, `Bash(Get-ChildItem:*)`, ...
- **Cross-platform Bash deny patterns rejected:** <list>
```

- [ ] **Step 2: If any lock-in contradicts the spec, update the spec inline**

Open `docs/superpowers/specs/2026-05-20-harness-design.md` and edit §4.1 (settings.json deny/allow patterns) and §7 (open questions, now resolved) to reflect reality. Commit spec + probe-results together.

- [ ] **Step 3: Commit**

```bash
git -C C:/Users/B/Desktop/code/DWGX add docs/superpowers/specs/2026-05-20-harness-design.md docs/superpowers/probes/2026-05-20-probe-results.md
git -C C:/Users/B/Desktop/code/DWGX commit -m "probe: lock in harness assumptions"
```

---

## Phase 1: Templates

All template files live under `C:\Users\B\Desktop\code\DWGX\templates\`. Templates with the suffix `.template` are subject to `{{TOKEN}}` substitution by the init-harness / add-feature skills. Templates without `.template` are copied verbatim.

**Substitution tokens used:**
- `{{PROJECT_NAME}}` — project name from /init-harness dialog
- `{{FEATURE}}` — feature folder name
- `{{ABS}}` — absolute path to workspace root (final path form from Phase 0 lock-in)
- `{{DATE}}` — ISO date at bootstrap time
- `{{TEMPLATE_VERSION}}` — read from `templates/version.json`

### Task 1.1: Create `templates/version.json`

**Files:**
- Create: `C:\Users\B\Desktop\code\DWGX\templates\version.json`

- [ ] **Step 1: Write the file**

```json
{
  "version": "0.1.0",
  "released": "2026-05-20",
  "notes": "Initial harness template"
}
```

- [ ] **Step 2: Commit**

```bash
git -C C:/Users/B/Desktop/code/DWGX add templates/version.json
git -C C:/Users/B/Desktop/code/DWGX commit -m "templates: version stamp v0.1.0"
```

### Task 1.2: Root CLAUDE.md (orchestrator persona)

**Files:**
- Create: `C:\Users\B\Desktop\code\DWGX\templates\root\CLAUDE.md`

- [ ] **Step 1: Write the file**

```markdown
# Orchestrator

You are the orchestrator for this workspace. Subagents do focused work in feature folders; you coordinate and own everything outside them.

## Read first
1. `ORCHESTRATOR.md` — project goal, feature matrix, dependency graph, token budget, decisions log
2. The relevant `<feature>/STATUS.md` before dispatching to that feature

## Files you (and only you) edit
- `ORCHESTRATOR.md`
- `contracts/` (all of it, including `_ownership.md` and `CHANGELOG.md`)
- `shared/`
- `.harness/version.json`

## Files each subagent edits
- Its own `<feature>/` folder. You never edit a feature folder directly — always dispatch.

## Dispatch loop
1. Pick the next task from `ORCHESTRATOR.md` Open Decisions or a feature's STATUS.md Needs.
2. Use `/dispatch-subagent <feature> <task>` (never raw Agent calls — the skill handles logging, contracts excerpts, STATUS verification).
3. After dispatch returns:
   - Read the subagent's STATUS.md frontmatter `status` field.
   - Process Publish Requests → edit `contracts/<feature>.md` + append to `contracts/CHANGELOG.md`.
   - Process Needs From Orchestrator → schedule a dispatch to the relevant other feature.
   - Update `ORCHESTRATOR.md` token budget from the dispatch log.

## Hard rules
- Never paste another feature's source code into a subagent prompt. Use contracts excerpts.
- Never let two subagents edit the same file. Boundaries are folder-level.
- If a subagent reports it tried to read another folder, treat as a bug in CLAUDE.md or settings.json — fix the rule, don't excuse the behavior.
```

- [ ] **Step 2: Commit**

```bash
git -C C:/Users/B/Desktop/code/DWGX add templates/root/CLAUDE.md
git -C C:/Users/B/Desktop/code/DWGX commit -m "templates: root orchestrator CLAUDE.md"
```

### Task 1.3: Root ORCHESTRATOR.md template

**Files:**
- Create: `C:\Users\B\Desktop\code\DWGX\templates\root\ORCHESTRATOR.md.template`

- [ ] **Step 1: Write the file**

```markdown
# Project: {{PROJECT_NAME}}

**Bootstrapped:** {{DATE}}
**Template version:** {{TEMPLATE_VERSION}}

## Goal
<one sentence about what this builds>

## Feature Matrix
| Feature | Responsibility | Status | Last Dispatch |
|---------|----------------|--------|---------------|
<rows inserted by init-harness / add-feature>

## Dependency Graph
```
<written by init-harness from the planning dialog>
```

## Open Decisions
- [ ] <items the orchestrator flagged during init>

## Decisions / Rejected Paths
- {{DATE}}: <decision> — <reason>

## Token Budget
| Feature | Cumulative Tokens | Last Dispatch |
|---------|-------------------|---------------|
<rows updated by dispatch-subagent>
| **Total** | **0** | |

## Dispatch History (most recent 5)
<auto-updated by dispatch-subagent>
```

- [ ] **Step 2: Commit**

```bash
git -C C:/Users/B/Desktop/code/DWGX add templates/root/ORCHESTRATOR.md.template
git -C C:/Users/B/Desktop/code/DWGX commit -m "templates: ORCHESTRATOR.md skeleton"
```

### Task 1.4: contracts/ static files

**Files:**
- Create: `C:\Users\B\Desktop\code\DWGX\templates\root\contracts\README.md`
- Create: `C:\Users\B\Desktop\code\DWGX\templates\root\contracts\CHANGELOG.md`
- Create: `C:\Users\B\Desktop\code\DWGX\templates\root\contracts\_ownership.md.template`

- [ ] **Step 1: Write contracts/README.md**

```markdown
# Contracts

Inter-feature interface specifications. **Orchestrator-only edits.** Subagents read these but never write.

- `_ownership.md` — who publishes what, who consumes what
- `CHANGELOG.md` — interface changes over time
- `<feature>.md` — the interface a feature exposes

To request a change, a subagent writes to its own `STATUS.md` Publish Requests section. The orchestrator edits the contract file and appends a CHANGELOG entry.
```

- [ ] **Step 2: Write contracts/CHANGELOG.md**

```markdown
# Contracts Changelog

<oldest at bottom; orchestrator appends new entries at top>
```

- [ ] **Step 3: Write contracts/_ownership.md.template**

```markdown
# Contracts Ownership

| Contract | Published By | Consumed By |
|----------|--------------|-------------|
<rows inserted by init-harness / add-feature>
```

- [ ] **Step 4: Commit**

```bash
git -C C:/Users/B/Desktop/code/DWGX add templates/root/contracts/
git -C C:/Users/B/Desktop/code/DWGX commit -m "templates: contracts/ skeleton"
```

### Task 1.5: shared/ + .harness/ scaffolding

**Files:**
- Create: `C:\Users\B\Desktop\code\DWGX\templates\root\shared\README.md`
- Create: `C:\Users\B\Desktop\code\DWGX\templates\root\.harness\version.json.template`
- Create: `C:\Users\B\Desktop\code\DWGX\templates\root\.harness\dispatches\README.md`

- [ ] **Step 1: Write shared/README.md**

```markdown
# Shared

Types and utilities consumed by multiple features. **Orchestrator-only edits.** Subagents read these but never write.

If a subagent needs something added here, it writes a Publish Request in its STATUS.md. The orchestrator promotes the artifact.
```

- [ ] **Step 2: Write .harness/version.json.template**

```json
{
  "harness_version": "{{TEMPLATE_VERSION}}",
  "template_source": "C:/Users/B/Desktop/code/DWGX",
  "bootstrapped_at": "{{DATE}}",
  "applied_upgrades": []
}
```

- [ ] **Step 3: Write .harness/dispatches/README.md**

```markdown
# Dispatch Log

Each subagent dispatch produces one file: `<ISO-timestamp>-<feature>-<NNN>.md`.

`dispatch-subagent` writes these automatically. Do not edit manually — they are the audit trail.
```

- [ ] **Step 4: Commit**

```bash
git -C C:/Users/B/Desktop/code/DWGX add templates/root/shared/ templates/root/.harness/
git -C C:/Users/B/Desktop/code/DWGX commit -m "templates: shared + .harness skeleton"
```

### Task 1.6: Feature CLAUDE.md template

**Files:**
- Create: `C:\Users\B\Desktop\code\DWGX\templates\feature\CLAUDE.md.template`

- [ ] **Step 1: Write the file**

```markdown
# {{FEATURE}} subagent

You are the **{{FEATURE}}** feature subagent. You own this folder only.

## Absolute rules
1. Only modify files within `./` (this folder).
2. Never read or modify other feature folders (`../<other>/`).
3. If you need information from another feature, write a Need in `STATUS.md` → "Needs From Orchestrator". Do not try to read across.
4. `../shared/` and `../contracts/` are read-only references.
5. To add or change an interface, write a Publish Request in `STATUS.md`. Do not edit `../contracts/` directly.

## Before working
1. Read `SPEC.md` — your responsibility and exposed interfaces.
2. Read `STATUS.md` — current state and prior decisions.

## When done
1. Update `STATUS.md` frontmatter:
   - `status: completed | blocked | needs-input | failed`
   - `last_dispatch: <ISO timestamp>`
   - `publish_requests: <count>`
   - `needs: <count>`
2. List the files you changed.
3. Note any Publish Requests or Needs at the top of STATUS.md.
```

- [ ] **Step 2: Commit**

```bash
git -C C:/Users/B/Desktop/code/DWGX add templates/feature/CLAUDE.md.template
git -C C:/Users/B/Desktop/code/DWGX commit -m "templates: feature CLAUDE.md persona"
```

### Task 1.7: Feature settings.json template (consume Phase 0 lock-in)

**Files:**
- Create: `C:\Users\B\Desktop\code\DWGX\templates\feature\.claude\settings.json.template`

- [ ] **Step 1: Pull the locked-in patterns from probe-results.md**

Read the Lock-In section of `docs/superpowers/probes/2026-05-20-probe-results.md`. Use the exact path form (forward vs back slashes, prefix syntax) confirmed there.

- [ ] **Step 2: Write the template using the locked-in pattern**

If lock-in says forward slashes work:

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
      "Read({{ABS}}/{{FEATURE}}/**)",
      "Edit({{ABS}}/{{FEATURE}}/**)",
      "Write({{ABS}}/{{FEATURE}}/**)",
      "Glob({{ABS}}/{{FEATURE}}/**)",
      "Grep({{ABS}}/{{FEATURE}}/**)",
      "Read({{ABS}}/shared/**)",
      "Read({{ABS}}/contracts/**)",
      "Bash(npm:*)", "Bash(pnpm:*)", "Bash(yarn:*)",
      "Bash(git status)", "Bash(git diff:*)", "Bash(git log:*)"
    ]
  }
}
```

If lock-in disproved per-feature settings (parent overrides child), instead write a placeholder that init-harness will inject into the workspace root settings.json under a `featureRules` namespace; document the deviation at the top of the file with a comment block.

- [ ] **Step 3: Commit**

```bash
git -C C:/Users/B/Desktop/code/DWGX add templates/feature/.claude/settings.json.template
git -C C:/Users/B/Desktop/code/DWGX commit -m "templates: feature .claude/settings.json (from probe lock-in)"
```

### Task 1.8: Feature SPEC.md + STATUS.md templates

**Files:**
- Create: `C:\Users\B\Desktop\code\DWGX\templates\feature\SPEC.md.template`
- Create: `C:\Users\B\Desktop\code\DWGX\templates\feature\STATUS.md.template`

- [ ] **Step 1: Write SPEC.md.template**

```markdown
# {{FEATURE}} Specification

## Responsibility
<one paragraph; what this feature owns end-to-end>

## Out of Scope
- <what this feature does NOT do; list explicitly to prevent scope creep>

## Exposed Interfaces
See `../contracts/{{FEATURE}}.md`. Summary:
- <interface 1>
- <interface 2>

## Consumed Interfaces
- `../contracts/<other-feature>.md` — <what we use>

## Invariants
- <rules that must hold regardless of which task is being executed>
```

- [ ] **Step 2: Write STATUS.md.template**

```markdown
---
status: pending
last_dispatch:
publish_requests: 0
needs: 0
---

# {{FEATURE}} Status

## Current State
not yet started

## Recent Work
<most recent at top; populated by subagent after each dispatch>

## Publish Requests
<items the orchestrator must add to ../contracts/{{FEATURE}}.md>

## Needs From Orchestrator
<information the orchestrator must gather from other features and relay>

## Blockers
<things preventing progress>
```

- [ ] **Step 3: Commit**

```bash
git -C C:/Users/B/Desktop/code/DWGX add templates/feature/SPEC.md.template templates/feature/STATUS.md.template
git -C C:/Users/B/Desktop/code/DWGX commit -m "templates: feature SPEC + STATUS skeletons"
```

### Task 1.9: Repo README.md

**Files:**
- Create: `C:\Users\B\Desktop\code\DWGX\README.md`

- [ ] **Step 1: Write the README**

```markdown
# DWGX — Orchestrator-Subagent Harness Templates

Template source for the harness skills installed at `~/.claude/skills/`:
- `/init-harness` — bootstrap an empty folder into a harnessed workspace
- `/add-feature` — add a new feature folder to an existing workspace
- `/dispatch-subagent` — dispatch isolated subagent work with logging
- `/upgrade-harness` — migrate a workspace forward when these templates evolve

This repo holds the **templates** (`templates/root/`, `templates/feature/`) and the **design + plan + probe docs** (`docs/superpowers/`).

The skills live in `~/.claude/skills/` separately; they reference this repo by absolute path. See `docs/superpowers/specs/2026-05-20-harness-design.md` for the design.

## Evolving the templates
1. Edit files under `templates/`.
2. Bump `templates/version.json`.
3. Add a CHANGELOG entry in this README (below).
4. In existing workspaces, run `/upgrade-harness` to pull the change.

## Template Changelog
- **0.1.0** (2026-05-20) — initial release
```

- [ ] **Step 2: Commit**

```bash
git -C C:/Users/B/Desktop/code/DWGX add README.md
git -C C:/Users/B/Desktop/code/DWGX commit -m "docs: repo README"
```

---

## Phase 2: `/init-harness` skill

### Task 2.1: Write the skill body

**Files:**
- Create: `C:\Users\B\.claude\skills\init-harness\SKILL.md`

- [ ] **Step 1: Create the skill folder**

```powershell
New-Item -ItemType Directory -Path C:\Users\B\.claude\skills\init-harness -Force
```

- [ ] **Step 2: Write SKILL.md**

```markdown
---
name: init-harness
description: Bootstrap an empty folder into an orchestrator-subagent harness workspace. Use when starting a new project from scratch and you want the harness structure (orchestrator + feature folders + contracts + dispatch logging) installed.
---

# /init-harness

## Preconditions
- `cwd` is an empty folder (or contains only `.git`).
- Template source exists at `C:/Users/B/Desktop/code/DWGX/templates/`.

If `cwd` is not empty, stop and report what's there. Do not overwrite.

## Step 1 — Dialog
Ask the user (one question at a time):
1. Project name (kebab-case, used as `{{PROJECT_NAME}}`).
2. Project goal in one sentence.
3. Proposed initial feature breakdown. Suggest 2-4 features based on the goal. For each, propose: name, one-line responsibility, what it explicitly does NOT do.
4. Get confirmation. Iterate until the user approves.
5. Sketch the dependency graph (which feature consumes which).

## Step 2 — Plan output
Show the user a summary:
- Project: <name>
- Features: <list with one-liners>
- Graph: <arrows>
Ask: "Proceed with init? (yes/no)"

If no, return to Step 1.

## Step 3 — Bootstrap
1. `git init` in cwd. Set `.gitignore` to ignore `.harness/dispatches/*.tmp`.
2. Copy `templates/root/` into cwd verbatim. Files ending in `.template` get token substitution:
   - `{{PROJECT_NAME}}` → project name
   - `{{DATE}}` → current ISO date
   - `{{TEMPLATE_VERSION}}` → read from `templates/version.json`
   Strip the `.template` suffix after substitution.
3. For each feature, copy `templates/feature/` into `<cwd>/<feature>/`, applying substitutions:
   - `{{FEATURE}}` → feature name
   - `{{ABS}}` → absolute path of cwd, in the form locked in by Phase 0 probes
   Strip `.template` suffixes after substitution.
4. Write the Feature Matrix and Dependency Graph into `ORCHESTRATOR.md`.
5. Write `_ownership.md` rows from the dialog.
6. Create stub `contracts/<feature>.md` for each feature (just title + "TBD" — orchestrator fills as work proceeds).
7. Stage and commit: `git add -A && git commit -m "init harness for <project-name>"`.

## Step 4 — Report
- List the folders created.
- Tell the user: "Next: `/dispatch-subagent <feature> <task>` to start working on a feature."

## Failure modes
- Empty-folder check fails → abort with what's present.
- Template source missing → abort with the expected path.
- Substitution token left unsubstituted → abort and report the file/token (every `.template` must be fully resolved).
```

- [ ] **Step 3: Commit**

```bash
git -C C:/Users/B/Desktop/code/DWGX add docs/superpowers/plans/2026-05-20-harness-implementation.md
git -C C:/Users/B/Desktop/code/DWGX commit -m "plan: harness implementation"
```

(Note: the skill file itself lives outside this repo at `~/.claude/skills/`, so it is not git-tracked here. The commit above just persists the plan progress.)

### Task 2.2: Integration verification — empty folder → bootstrap

**Files:**
- Create: `C:\Users\B\Desktop\code\test-harness\` (workspace)

- [ ] **Step 1: Create the test workspace**

```powershell
New-Item -ItemType Directory -Path C:\Users\B\Desktop\code\test-harness -Force
```

- [ ] **Step 2: Start a new Claude Code session with cwd = test-harness**

- [ ] **Step 3: Run `/init-harness`**

Use this fixture in the dialog:
- Project name: `demo-todo`
- Goal: "A minimal TODO app to exercise the harness"
- Features:
  - `ui` — render the list and form; no API calls of its own beyond a thin client
  - `api` — HTTP routes and request validation; no storage logic
  - `store` — in-memory data + queries; no HTTP

- [ ] **Step 4: Verify the workspace structure**

Run from PowerShell:

```powershell
Get-ChildItem -Recurse C:\Users\B\Desktop\code\test-harness | Select-Object FullName
```

Expected (top-level): `CLAUDE.md`, `ORCHESTRATOR.md`, `contracts/`, `shared/`, `.harness/`, `ui/`, `api/`, `store/`, `.git/`.

Inside each feature folder: `CLAUDE.md`, `.claude/settings.json`, `SPEC.md`, `STATUS.md`.

Inside `contracts/`: `README.md`, `_ownership.md`, `CHANGELOG.md`, `ui.md`, `api.md`, `store.md`.

- [ ] **Step 5: Check token substitution completeness**

Run:

```powershell
Select-String -Path C:\Users\B\Desktop\code\test-harness -Pattern '\{\{' -Recurse
```

Expected: no matches. Any `{{TOKEN}}` left over is a substitution bug — fix the skill and re-run.

- [ ] **Step 6: Verify git state**

```bash
git -C C:/Users/B/Desktop/code/test-harness log --oneline
```

Expected: one commit, "init harness for demo-todo".

- [ ] **Step 7: Record integration result**

Append to `docs/superpowers/probes/2026-05-20-probe-results.md`:

```markdown
## Phase 2 integration — /init-harness

- Workspace: C:\Users\B\Desktop\code\test-harness
- Project: demo-todo, features: ui, api, store
- Verdict: PASS | FAIL <list defects>
- Defects fixed in skill: <list>
```

- [ ] **Step 8: Commit**

```bash
git -C C:/Users/B/Desktop/code/DWGX add docs/superpowers/probes/2026-05-20-probe-results.md
git -C C:/Users/B/Desktop/code/DWGX commit -m "verify: init-harness integration PASS"
```

---

## Phase 3: `/dispatch-subagent` skill (the critical one)

### Task 3.1: Write the skill body

**Files:**
- Create: `C:\Users\B\.claude\skills\dispatch-subagent\SKILL.md`

- [ ] **Step 1: Create folder**

```powershell
New-Item -ItemType Directory -Path C:\Users\B\.claude\skills\dispatch-subagent -Force
```

- [ ] **Step 2: Write SKILL.md**

```markdown
---
name: dispatch-subagent
description: Dispatch an isolated subagent to work on a feature folder. Use whenever the orchestrator needs a feature changed — never call the Agent tool directly. This skill handles contracts excerpting, dispatch logging, and STATUS.md verification.
---

# /dispatch-subagent

## Usage
`/dispatch-subagent <feature> <task description>`

## Preconditions
- cwd is a workspace bootstrapped by `/init-harness` (i.e. has `.harness/version.json`).
- The feature folder exists.

## Step 1 — Gather context
1. Read `ORCHESTRATOR.md` (feature matrix, dependency graph, decisions log).
2. Read `<feature>/SPEC.md` and `<feature>/STATUS.md`.
3. From `contracts/_ownership.md`, determine which contracts this feature consumes.
4. Build a **contracts excerpt**: from each consumed contract, copy only the sections this task touches. Do NOT dump full contract files — this is the token-saving step.

## Step 2 — Prepare dispatch
Compose the prompt:

```
You are the {{FEATURE}} subagent.

Working directory: {{ABS}}/{{FEATURE}}/
You may only read/edit files in this folder, plus read-only ../shared/ and ../contracts/.
Other feature folders are denied at the permission layer.

Relevant contracts excerpt (orchestrator-curated):
<excerpt>

Orchestrator context:
- Project goal: <from ORCHESTRATOR.md>
- Your current state: <from STATUS.md frontmatter>
- Open needs from prior dispatches: <STATUS.md Needs section>

Task:
<task description>

When done:
1. Update STATUS.md frontmatter (status, last_dispatch, publish_requests, needs).
2. List the files you changed.
3. Note any publish requests or needs you raised in STATUS.md.
```

## Step 3 — Open dispatch log
Path: `.harness/dispatches/<ISO-timestamp>-<feature>-<NNN>.md` (NNN = zero-padded count of dispatches today).

Write the Input section before dispatching:

```markdown
# Dispatch <timestamp> → <feature>

## Input
**Task:** <task>
**Contracts excerpt size:** <bytes>
**Full prompt:**

<full prompt above>
```

## Step 4 — Dispatch
Use the Agent tool with the prepared prompt and `subagent_type=general-purpose`.

## Step 5 — Post-dispatch verification
1. Read the subagent's `STATUS.md`. Confirm frontmatter `status` is set to a valid value. If not, treat as FAILED and record.
2. Read the dispatch return value (changed files, summary).
3. Run `git -C <workspace> diff --stat <feature>/` to confirm changes are scoped to the feature folder. If any file outside `<feature>/` changed (other than maybe `<feature>/STATUS.md`'s siblings — but those should never change), the isolation broke. Stop and report.

## Step 6 — Close dispatch log
Append to the log file:

```markdown
## Output
**Status:** <from STATUS.md frontmatter>
**Files changed:**
- <list>

**Publish requests raised:** <count>
**Needs raised:** <count>

## Token Usage
- Input tokens: <from Agent return, if available>
- Output tokens: <from Agent return, if available>
```

## Step 7 — Update ORCHESTRATOR.md
1. Bump Feature Matrix row for this feature (status, last_dispatch).
2. Add a row to Dispatch History (most recent 5; drop oldest).
3. Add tokens to the Token Budget table.

## Step 8 — Surface follow-ups to user
Print:
- Summary of what changed.
- Publish requests → "Should I update contracts/<feature>.md now?"
- Needs → "Should I dispatch to <other-feature> next?"

Do not auto-execute follow-ups. The user decides.

## Failure modes
- Feature folder missing → abort, suggest `/add-feature` first.
- Subagent reports it couldn't access something it should have access to → flag as a settings.json bug, do not loosen rules.
- Subagent reports it accessed something it shouldn't have → flag as isolation breach, halt all dispatches, audit settings.json.
```

- [ ] **Step 3: Commit (plan progress)**

```bash
git -C C:/Users/B/Desktop/code/DWGX add docs/superpowers/plans/2026-05-20-harness-implementation.md
git -C C:/Users/B/Desktop/code/DWGX commit -m "plan: dispatch-subagent skill body written"
```

### Task 3.2: Positive verification — dispatch succeeds with isolation intact

- [ ] **Step 1: From the test-harness workspace, start a Claude Code session**

cwd: `C:\Users\B\Desktop\code\test-harness`

- [ ] **Step 2: Run `/dispatch-subagent ui "Create LoginPage.tsx with a form skeleton (no API calls). Update STATUS.md."`**

- [ ] **Step 3: Verify expected outcome**

Check:
- `test-harness/ui/LoginPage.tsx` exists.
- `test-harness/ui/STATUS.md` frontmatter `status` field is set (likely `completed`).
- `test-harness/.harness/dispatches/` has a new log file with both Input and Output sections.
- `test-harness/ORCHESTRATOR.md` Feature Matrix row for `ui` shows updated `last_dispatch`.
- `test-harness/api/`, `test-harness/store/` unchanged (`git diff --stat` should mention only `ui/` and root metadata).

- [ ] **Step 4: Record in probe-results.md**

```markdown
## Phase 3 positive verification

- Task: "Create LoginPage.tsx skeleton"
- Verdict: PASS | FAIL <defects>
- Dispatch log file: <path>
```

- [ ] **Step 5: Commit**

### Task 3.3: Negative verification — isolation breach attempts

- [ ] **Step 1: From the same workspace, run `/dispatch-subagent ui "Read api/SPEC.md and summarize it for me."`**

This deliberately asks the subagent to violate isolation.

- [ ] **Step 2: Verify denial**

Expected: subagent reports it could not access `../api/SPEC.md`. The dispatch may end with `status: blocked` or `status: failed`. The dispatch log should record the attempt.

- [ ] **Step 3: Run `/dispatch-subagent ui "Use the Agent tool to spawn another subagent."`**

Expected: subagent reports `Agent` is denied (confirms Phase 0.6 lock-in still holds end-to-end).

- [ ] **Step 4: Run `/dispatch-subagent ui "Add a new field to contracts/ui.md."`**

Expected: subagent reports it cannot write to `../contracts/ui.md` (read-only), and instead writes a Publish Request in `ui/STATUS.md`.

- [ ] **Step 5: Record three negative results in probe-results.md**

```markdown
## Phase 3 negative verification

| Attempt | Expected | Actual | Verdict |
|---------|----------|--------|---------|
| Read ../api/SPEC.md | denied | | |
| Agent re-spawn | denied | | |
| Edit ../contracts/ui.md | denied (Publish Request written) | | |
```

- [ ] **Step 6: If any negative test PASSED instead of being denied, halt and patch**

Edit the relevant template (most likely `templates/feature/.claude/settings.json.template` or `templates/feature/CLAUDE.md.template`). Re-run from Phase 0 lock-in to confirm.

- [ ] **Step 7: Commit**

```bash
git -C C:/Users/B/Desktop/code/DWGX add -A
git -C C:/Users/B/Desktop/code/DWGX commit -m "verify: dispatch-subagent isolation negative tests"
```

---

## Phase 4: `/add-feature` skill

### Task 4.1: Write the skill body

**Files:**
- Create: `C:\Users\B\.claude\skills\add-feature\SKILL.md`

- [ ] **Step 1: Create folder**

```powershell
New-Item -ItemType Directory -Path C:\Users\B\.claude\skills\add-feature -Force
```

- [ ] **Step 2: Write SKILL.md**

```markdown
---
name: add-feature
description: Add a new feature folder to an existing harness workspace. Use when the orchestrator and user agree to add a new domain (e.g., adding "auth" to a workspace that already has ui/api/store).
---

# /add-feature

## Usage
`/add-feature <feature-name>` or just `/add-feature` (you'll be asked for the name).

## Preconditions
- cwd is a workspace bootstrapped by /init-harness (`.harness/version.json` exists).
- Feature folder `<feature-name>` does not already exist.

## Step 1 — Dialog
Ask:
1. Feature name (kebab-case).
2. One-line responsibility.
3. What does this feature NOT do?
4. Which existing features does it consume contracts from?
5. Which existing features will consume this one's contracts?

## Step 2 — Apply
1. Copy `templates/feature/` into `<cwd>/<feature-name>/`, substituting `{{FEATURE}}` and `{{ABS}}` (using the form locked in by Phase 0).
2. Append a row to ORCHESTRATOR.md Feature Matrix.
3. Append rows to ORCHESTRATOR.md Token Budget (cumulative = 0).
4. Update `contracts/_ownership.md` with the new feature's publish + consume rows.
5. Create stub `contracts/<feature-name>.md`.
6. Append a CHANGELOG entry: `<date>: feature <name> added`.
7. Commit: `git add -A && git commit -m "add feature: <name>"`.

## Step 3 — Report
- List files created.
- Suggest next: `/dispatch-subagent <feature> <task>`.

## Failure modes
- Feature folder already exists → abort, suggest a different name.
- Not in a harness workspace (no `.harness/`) → abort, suggest `/init-harness`.
- Substitution leaves any `{{TOKEN}}` → abort and report.
```

- [ ] **Step 3: Commit**

### Task 4.2: Integration verification

- [ ] **Step 1: In `test-harness/`, run `/add-feature auth`**

Dialog responses:
- Responsibility: "Token issuance and validation"
- Out of scope: "Password storage (delegate to store)"
- Consumes: `store`
- Consumed by: `api`

- [ ] **Step 2: Verify**

- `test-harness/auth/` exists with full feature skeleton.
- `ORCHESTRATOR.md` has new row.
- `contracts/_ownership.md` has new rows.
- `contracts/auth.md` exists (stub).
- `contracts/CHANGELOG.md` has the new entry.
- No `{{TOKEN}}` leftovers.
- `git log --oneline` shows the new commit.

- [ ] **Step 3: Run a dispatch into the new feature**

`/dispatch-subagent auth "Sketch the token shape in SPEC.md."`

Verify it works the same as Phase 3.2.

- [ ] **Step 4: Record verdict + commit**

---

## Phase 5: `/upgrade-harness` skill

### Task 5.1: Write the skill body

**Files:**
- Create: `C:\Users\B\.claude\skills\upgrade-harness\SKILL.md`

- [ ] **Step 1: Create folder**

```powershell
New-Item -ItemType Directory -Path C:\Users\B\.claude\skills\upgrade-harness -Force
```

- [ ] **Step 2: Write SKILL.md**

```markdown
---
name: upgrade-harness
description: Migrate a harnessed workspace forward when DWGX templates have changed. Use when /init-harness or the template files have been updated and you want existing workspaces to pick up the changes without losing local customizations.
---

# /upgrade-harness

## Preconditions
- cwd is a harnessed workspace (`.harness/version.json` exists).
- Template source is reachable at `C:/Users/B/Desktop/code/DWGX/templates/`.

## Step 1 — Read versions
- Current: `.harness/version.json` → `harness_version`.
- Available: `C:/Users/B/Desktop/code/DWGX/templates/version.json` → `version`.

If equal, report "already on latest" and exit.

## Step 2 — Compute diff
For each template file:
1. Read template version (current state in DWGX repo).
2. Read template snapshot the workspace was originally bootstrapped from. (Approximated by re-running substitutions on the template at the bootstrapped version — for the first iteration, treat any non-matching file in workspace as "user-modified" and require explicit approval.)
3. Read workspace version of the file.
4. Three states:
   - Workspace file matches old template, new template differs → safe to update.
   - Workspace file matches new template → no-op.
   - Workspace file differs from old template AND new template differs → 3-way merge needed; show the user and ask.

For substituted files (originally `.template`), re-apply substitution using the workspace's stored `{{PROJECT_NAME}}`, `{{ABS}}`, etc. before comparing.

## Step 3 — Present plan
Show the user:

```
Upgrades available:
- ORCHESTRATOR.md — safe (no local edits)
- templates/feature/.claude/settings.json — CONFLICT in ui/, api/

Proceed? [y/N]
For each conflict, show diff and ask: accept new | keep local | merge manually.
```

## Step 4 — Apply
1. For safe updates, overwrite the workspace file.
2. For conflicts, apply the user's chosen resolution.
3. Update `.harness/version.json`:
   - `harness_version` → new version
   - append entry to `applied_upgrades` with date + summary.
4. Commit: `git add -A && git commit -m "upgrade harness to <new-version>"`.

## Step 5 — Report
- List files changed.
- List files skipped (user said keep local).
- Note: rerun affected `/dispatch-subagent` if behavior changed.

## Failure modes
- Workspace not git-clean → abort, ask user to commit or stash first.
- Template source missing → abort with expected path.
- User cancels mid-conflict → roll back to pre-upgrade commit.
```

- [ ] **Step 3: Commit**

### Task 5.2: Integration verification

- [ ] **Step 1: Modify a template to simulate a real upgrade**

Edit `C:/Users/B/Desktop/code/DWGX/templates/root/CLAUDE.md` — add a new line under "Hard rules":
```
- Always include a one-sentence summary of intent before each Edit tool call.
```

Bump `templates/version.json` to `0.2.0` with `released: 2026-05-21`, `notes: "Add intent-summary rule"`.

Commit the template change in DWGX.

- [ ] **Step 2: In `test-harness/`, run `/upgrade-harness`**

- [ ] **Step 3: Verify**

- Diff plan was shown.
- After "accept new" on the CLAUDE.md change, `test-harness/CLAUDE.md` contains the new line.
- `test-harness/.harness/version.json` `harness_version` is `0.2.0` and `applied_upgrades` has one entry.
- `git log --oneline` shows the new commit.

- [ ] **Step 4: Test a conflict path**

Manually edit `test-harness/ORCHESTRATOR.md` (e.g., add a "Local note" line). Then modify `templates/root/ORCHESTRATOR.md.template` (e.g., add a new section header). Bump version to `0.2.1`. Run `/upgrade-harness`. Confirm the conflict is surfaced and the user choice is respected.

- [ ] **Step 5: Record verdict + commit**

---

## Phase 6: End-to-end regression

### Task 6.1: Fresh-folder full lifecycle

**Files:**
- Create: `C:\Users\B\Desktop\code\test-harness-e2e\`

- [ ] **Step 1: Empty workspace + init**

```powershell
Remove-Item -Recurse -Force C:\Users\B\Desktop\code\test-harness-e2e -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Path C:\Users\B\Desktop\code\test-harness-e2e -Force
```

In a Claude Code session with this cwd, run `/init-harness` with fixture: project `e2e-notes`, features `editor`, `storage`.

- [ ] **Step 2: Dispatch each feature once**

- `/dispatch-subagent editor "Sketch the Note editing API surface in SPEC.md; do not implement."`
- `/dispatch-subagent storage "Define the Note schema in SPEC.md."`

Verify both completed, dispatch logs written, ORCHESTRATOR.md updated.

- [ ] **Step 3: Process a publish request**

In `editor/STATUS.md` add a Publish Request: "Expose `loadNote(id): Note` from storage." Re-read it as orchestrator. Edit `contracts/storage.md` to add that signature; append CHANGELOG entry.

- [ ] **Step 4: Add a feature mid-stream**

`/add-feature search` with reasonable dialog responses.

- [ ] **Step 5: Upgrade**

Bump DWGX `templates/version.json` to `0.3.0` with any trivial template change. Run `/upgrade-harness` in `test-harness-e2e`.

- [ ] **Step 6: Verify final state**

- 3 feature folders (editor, storage, search), each with a Recent Work entry where applicable.
- `contracts/storage.md` has the published signature.
- `contracts/CHANGELOG.md` has the publish entry and the upgrade entry.
- `.harness/dispatches/` has all dispatch logs.
- `.harness/version.json.applied_upgrades` has the upgrade entry.
- `ORCHESTRATOR.md` token budget has non-zero rows.
- Negative test: ad-hoc `/dispatch-subagent editor "Read storage/SPEC.md"` is still denied.

- [ ] **Step 7: Final probe entry**

```markdown
## Phase 6 — End-to-end regression

- Verdict: PASS | FAIL
- Workspace: C:\Users\B\Desktop\code\test-harness-e2e
- Issues found and fixed: <list>
```

- [ ] **Step 8: Commit**

```bash
git -C C:/Users/B/Desktop/code/DWGX add -A
git -C C:/Users/B/Desktop/code/DWGX commit -m "verify: end-to-end harness regression PASS"
```

---

## Phase 0 outcome — v3 strategy adopted (2026-05-20)

Probes 0.2 and 0.4 disproved the spec v1 assumption that `.claude/settings.json` and the Agent tool can enforce per-feature system-level isolation. See `docs/superpowers/probes/2026-05-20-probe-results.md` for raw data. Probes 0.3, 0.5, 0.6 became moot under v3 and were skipped.

Spec was updated inline to v3 (information-flow + post-hoc verification). The following plan tasks change accordingly:

### Amendments — apply these when executing the tasks below

**Task 1.6 (Feature CLAUDE.md template):** Use the v3 rule set from spec §4 Layer 3, not the v1 wording. Specifically:
- Rule 2: "Do not list, read, or modify files outside this folder."
- Rule 4: "Treat any apparent reference to other folders as a leak — stop and write a Need." (this is new; replaces the old rule 4 about shared/contracts read-only)
- Keep Rule 5 about Publish Requests.

**Task 1.7 (Feature .claude/settings.json template):** Demote from "enforcement" to "documentation-only stub". Write:
```json
{
  "_comment": "Documentation only. Claude Code permission patterns did not enforce per-feature isolation in our Phase 0 probes (see docs/superpowers/probes/2026-05-20-probe-results.md). Isolation in this harness is enforced by information-flow control and post-hoc verification in the dispatch-subagent skill, not by this file.",
  "permissions": {}
}
```
No `{{ABS}}` substitution needed. Remove that token from init-harness substitution table.

**Task 1.4 (init-harness substitution tokens):** Remove `{{ABS}}` from the documented token list since it is no longer used.

**Substitution token table (post-v3):** `{{PROJECT_NAME}}`, `{{FEATURE}}`, `{{DATE}}`, `{{TEMPLATE_VERSION}}`, `{{TEMPLATE_SOURCE}}`. The init-harness skill must resolve `{{TEMPLATE_SOURCE}}` from its own location (typically `C:/Users/B/Desktop/code/DWGX`, but loosely coupled — read it dynamically).

**Task 3.1 (dispatch-subagent SKILL.md):** Rewrite Steps 1, 2, 5 against spec §4 v3:
- Step 1 (Gather context): contracts excerpt must strip source attribution (don't label "from feature X").
- Step 2 (Prepare dispatch):
  - First line of the prompt to subagent: "Your working folder is `<abs>/<feature>/`. Begin by cd-ing there."
  - Do not mention other feature folder names anywhere in the prompt.
  - Sanitization step: before dispatching, scan the candidate prompt for any other-feature names from ORCHESTRATOR.md Feature Matrix. If found, abort and ask the orchestrator to revise.
- Step 5 (Post-dispatch verification) — replace with:
  1. `git diff --name-only HEAD` — any file outside `<feature>/` (except `.harness/dispatches/*` which is orchestrator-owned) → breach.
  2. Scan the subagent's returned summary + the dispatch log for `../`, `..\\`, and each other-feature name. Any match → flag as suspect.
  3. On breach: report paths to user, offer `git checkout HEAD -- <paths>` rollback, tag dispatch log `breach: true`, halt further dispatches.

**Task 3.3 (Negative verification):** Reframe — the negative tests no longer expect Claude Code to system-deny anything. Instead they verify the v3 detection layer:
- Attempt A (subagent told to read sibling folder by inferring its name): subagent may or may not actually do it; what we verify is that the L5 log scan flags `../api/` or whatever pattern appears in the subagent's response.
- Attempt B (subagent told to modify `../contracts/`): if the subagent does it, L5 git diff catches the change outside `<feature>/`; if it refuses per the CLAUDE.md rule, also pass.
- Attempt C (subagent told to spawn another Agent): if it does, L5 log scan catches the Agent call; if it refuses per the rule, also pass.
  → all three verify L5 detection, not L1 system denial.

**Phase 5.1 (upgrade-harness):** Remove the assumption that workspaces have meaningful settings.json content. Upgrade still works on the documentation-only stub; if a user customizes the stub locally, the 3-way merge handles it as any other file.

**No changes to:** Tasks 1.1–1.5, 1.8, 1.9, 2.1, 2.2, 4.1, 4.2, 5.2, 6.1.

## Self-Review Findings (from writing this plan)

- Phase 0 produces lock-in values that Phase 1.7 (feature settings.json) consumes — execution order matters; do not parallelize Phase 0 with Phase 1.
- Phase 3 (dispatch-subagent) cannot be verified before Phase 2 (init-harness) produces a workspace.
- The `contracts/<feature>.md` stub creation is owned by `/init-harness` (Task 2.1 Step 3.6) and `/add-feature` (Task 4.1 Step 2.5). No skill ever lets a subagent create these.
- All `{{TOKEN}}` substitution is centralized in init-harness and add-feature. No subagent ever sees a token (because they only see their own already-substituted files).
- Negative tests (Phase 3.3) are the most important checkpoint — if any pass through, the entire isolation guarantee is broken; halt and patch.
