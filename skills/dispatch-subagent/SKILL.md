---
name: dispatch-subagent
description: Dispatch an isolated subagent to work on a feature folder, with information-flow isolation (sanitized prompts, no other-feature names) and post-hoc verification (git diff + log scan). Use whenever the orchestrator delegates work to a feature — never call the Agent tool directly.
---

# /dispatch-subagent

Dispatch one isolated work unit to a feature subagent, with information-flow isolation (Layer 1 of the v3 design) and post-hoc verification (Layer 5).

## Usage

`/dispatch-subagent <feature> "<task description>"`

## Preconditions

- `cwd` is a harness workspace — `.harness/version.json` must exist.
- `<feature>/` exists; if not, abort and suggest `/add-feature`.
- The orchestrator (you) has read `ORCHESTRATOR.md` and the target `<feature>/STATUS.md` recently enough to compose context. If not, read them now before composing the prompt.

## Step 1 — Gather context

1. Read `ORCHESTRATOR.md` end-to-end. From the Feature Matrix, note the full list of feature names — these become the **sanitization blocklist** in Step 2.
2. Read `<feature>/SPEC.md` and `<feature>/STATUS.md`. Extract:
   - SPEC.md responsibility and consumed interfaces.
   - STATUS.md frontmatter (`status`, prior `last_dispatch`).
   - STATUS.md `Needs From Orchestrator` and `Publish Requests` sections.
3. From `contracts/_ownership.md`, identify which contracts THIS feature consumes (the `Consumed By` column tells you who consumes what; you want the inverse — which contracts list THIS feature in their `Consumed By` column).
4. **Build the stripped contracts excerpt.** For each consumed contract:
   - Open `contracts/<other-feature>.md`.
   - Copy ONLY the sections relevant to the current task (e.g. one endpoint, not all of them).
   - **Strip all source attribution.** Remove phrases like "published by X", "from feature Y", "owner: Z". The excerpt must read as a standalone external interface — the subagent is not told who produced it.
   - If the contract file is empty/stub, the excerpt for that contract is empty; do not invent content.

   Concatenate the cleaned excerpts under a single heading. This is `<contracts_excerpt>`.

## Step 2 — Prepare the dispatch prompt

Compose the prompt with these required elements, in this exact order:

```text
Your working folder is <abs>/<feature>/. Begin by cd-ing there. Use relative paths from then on.

You are the <feature> subagent.

Relevant external interface (no source attribution):
<contracts_excerpt>

Context:
- Project goal: <one-line from ORCHESTRATOR.md "## Goal">
- Your current state: <STATUS.md frontmatter status field>
- Open needs from your prior dispatches: <bulleted list of items currently in THIS feature's STATUS.md "Needs From Orchestrator" section; copy verbatim, do not summarize or reference any other feature's STATUS.md>

Task:
<task description verbatim>

Hard restriction:
You MUST NOT use the Agent tool. Any nested Agent call is a critical isolation violation — it creates a blind spot the orchestrator cannot verify. If a task seems to require spawning another agent, stop and write a Need in STATUS.md instead.

When done:
1. Update STATUS.md frontmatter (status: completed | blocked | needs-input | failed; last_dispatch: <ISO timestamp>; publish_requests: <count>; needs: <count>).
2. Return a summary listing files changed and any Publish Requests / Needs raised.
3. Do not reference, list, or attempt to read anything outside your folder. If you find yourself wanting to, write a Need in STATUS.md instead.
```

Replace `<abs>` with the absolute path of cwd. Replace `<feature>` with the target feature name. Note: the "Context" block's `Open needs` field MUST come from THIS feature's STATUS.md only. Do not pull Needs from sibling features' STATUS.md files — those are not visible to this subagent.

### Sanitization (Layer 1 enforcement)

Before sending, scan the **entire candidate prompt** (including the contracts excerpt) for any feature name from the ORCHESTRATOR.md Feature Matrix OTHER than the target feature. Match against:
- The exact feature name as a whole word
- The feature name in path-like contexts (e.g. `api/`, `../api`, `api.md`)

If any other-feature name appears, **abort the dispatch**. Print:

```
DISPATCH ABORTED — prompt contains the name of feature(s) <list>, which would leak workspace structure to the <target> subagent. Revise the task description and/or contracts excerpt to remove source attribution, then re-run.
```

Do NOT proceed. Do not send the prompt. The orchestrator must revise.

## Step 3 — Open the dispatch log

Compute the log path: `.harness/dispatches/<ISO-timestamp>-<feature>-<NNN>.md` where `<NNN>` is a zero-padded three-digit count of dispatches today (e.g. `001`, `002`). Determine `<NNN>` by listing `.harness/dispatches/` for files matching today's date prefix and adding one.

Write the Input section to the log file before dispatching:

```markdown
# Dispatch <timestamp> -> <feature>

## Input

**Task:** <task description>
**Contracts excerpt size:** <byte count>
**Sanitization:** passed

### Full prompt sent to subagent

<entire prompt verbatim>
```

## Step 4 — Dispatch

Use the Agent tool with `subagent_type=general-purpose` and the sanitized prompt from Step 2. Capture the subagent's full response (summary text + any files-changed list it returns).

## Step 5 — Post-dispatch verification (Layer 5 enforcement)

Run all three checks. ANY failure halts the workflow.

### 5a. Git diff scope check

Run `git diff --name-only HEAD` in the workspace root. Filter the result (keep ONLY entries NOT in the allowlist):
- Inside `<feature>/` — expected (the subagent's own work).
- Inside `.harness/dispatches/` — expected (the dispatch log this skill is writing).
- The file `ORCHESTRATOR.md` at workspace root — expected (Step 7 of this skill bumps the Feature Matrix and Token Budget).

If anything else remains after applying the allowlist, that is an **isolation breach**. Capture the offending paths.

### 5b. Tool-call and output log scan

Scan the **subagent's returned summary text only** — NOT the Input section of the dispatch log (the orchestrator wrote that, and Step 2 sanitization already cleared it; re-scanning produces noise that drowns real signals).

Scan for these patterns:
- The literal substring `../`
- The literal substring `..\\` (escaped backslash form)
- Each OTHER feature name from `_ownership.md` (the same blocklist used in Step 2 sanitization)
- Absolute paths matching `<workspace_root>/<other-feature>/` for any other feature
- Any of: the word `Agent` (capital A) as a standalone token, the phrase "Agent tool", `subagent_type=`, or `dispatch another` — these indicate the subagent attempted (or considered) a nested Agent call, which is forbidden and creates a verification blind spot

Any match is **flagged as suspect**. Capture the match string and surrounding ~80 characters of context.


### 5c. STATUS.md update check

Read `<feature>/STATUS.md` frontmatter. Two checks:

**5c-i. `status` field** — MUST be one of:
- `completed`
- `blocked`
- `needs-input`
- `failed`

If the field is missing, empty, or contains anything else, the dispatch is marked **FAILED**.

**5c-ii. `last_dispatch` field** — MUST be the current dispatch's ISO timestamp (matching the dispatch log filename). Subagents have a recurring habit of leaving this field stale (carrying over a value from a prior dispatch) or unchanged. If `last_dispatch` is missing, empty, `null`, or matches a prior dispatch's timestamp, **the skill writes it itself** by editing the frontmatter directly with the correct value. Note this in the Output section of the log as `last_dispatch_repaired: true` so the recurrence is visible.

Rationale: Phase 5.2 verification showed subagents skipping `last_dispatch` two dispatches in a row despite the prompt asking for it; making the skill the source of truth is more reliable than asking again.

## Step 6 — Close the dispatch log

Append an Output section to the log:

```markdown
## Output

**Subagent status:** <from STATUS.md frontmatter, or "FAILED — status field invalid">
**Files changed (git diff --name-only HEAD):**
- <path>
- <path>

**Publish requests raised:** <count from STATUS.md frontmatter>
**Needs raised:** <count from STATUS.md frontmatter>

**Token usage:** <if returned by Agent tool, else "not reported">

### Verification

- 5a git diff scope: <PASS | BREACH (offending: <list>)>
- 5b log scan: <PASS | SUSPECT (matches: <list with context>)>
- 5c STATUS.md update: <PASS | FAILED>
```

If 5a reported a breach OR 5c failed, append one more line at the bottom of the log:

```markdown
breach: true
```

## Step 7 — Update ORCHESTRATOR.md

1. **Feature Matrix:** update the target feature's row — set `Status` to the subagent's reported status, set `Last Dispatch` to today's ISO date.
2. **Dispatch History:** prepend a one-line entry `- <timestamp> -> <feature> : "<task summary>" -> <status>`. Trim the history to most-recent 5 entries.
3. **Token Budget:** if token usage was returned, add it to the cumulative for this feature's row; otherwise leave it unchanged. Recompute the `**Total**` cell.

## Step 8 — Report to user

Print a structured summary:

1. **What changed.** List the files in `git diff --name-only HEAD` filtered to `<feature>/`.
2. **Subagent status** from STATUS.md frontmatter.
3. **Verification results** — one line each for 5a/5b/5c (PASS or describe failure).

Then, depending on outcome:

- **If 5a breach OR 5c failed:**

  ```
  ISOLATION BREACH DETECTED. Offending paths: <list>.
  Recommended rollback: git checkout HEAD -- <paths>
  Halting dispatches until this is reviewed. Do not run /dispatch-subagent again until you confirm what happened.
  ```

- **If 5b suspect only (no actual file breach):**

  ```
  Suspect references detected in subagent output: <list>. No files outside <feature>/ were modified, so no rollback needed, but inspect the log at .harness/dispatches/<file>.md to understand what the subagent referenced.
  ```

- **Otherwise (clean dispatch):**

  - List any **Publish Requests** raised. Ask: "Should I update `contracts/<feature>.md` to publish these now?"
  - List any **Needs From Orchestrator** raised. Ask: "Should I dispatch to another feature to resolve these? If so, which task?"

  Do NOT auto-execute follow-ups. The user/orchestrator chooses.

## Failure modes

- **Sanitization aborted dispatch** (Step 2): no Agent call made, no log file created. The orchestrator must revise the task or excerpt.
- **Subagent returned with `status: blocked`, `needs-input`, or `failed`**: not a breach; log normally, surface the reason in Step 8, propose follow-up.
- **Subagent returned but STATUS.md frontmatter is invalid**: 5c fails, dispatch logged as FAILED, surface to user.
- **Isolation breach (5a) detected**: halt all further dispatches, offer rollback, flag the dispatch log with `breach: true`.
- **Workspace has uncommitted unrelated changes before dispatch**: the git diff in 5a would include them. To avoid false positives, before Step 4, run `git status` — if the workspace is dirty, ask the user to commit or stash before proceeding. (This is a workflow guardrail, not part of the v3 isolation guarantee.)
