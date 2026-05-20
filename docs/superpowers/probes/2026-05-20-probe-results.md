# Probe Results — Harness Design Open Questions

**Date:** 2026-05-20
**Workspace:** `C:\Users\B\Desktop\code\probe-harness\`

Each row corresponds to one of the spec §7 open questions. Filled in as probes are run.

| # | Question | Verdict | Working Pattern |
|---|----------|---------|-----------------|
| 0.2 | deny `Read(**)` + absolute-path allow ordering | **FAIL** (3 rounds) | No working deny pattern blocks cwd-external reads via cwd-relative tool calls |
| 0.3 | parent + child `.claude/settings.json` merge | SKIP | L1 abandoned; merge rules moot |
| 0.4 | Agent tool cwd behavior | **NO ISOLATION** | Subagent inherits parent cwd + parent permissions; Agent tool has no cwd parameter |
| 0.5 | PowerShell `Get-Content`/`Get-ChildItem` deny pattern matching | SKIP | L1 abandoned |
| 0.6 | `Agent(*)` deny blocks subagent re-spawn | SKIP (deferred) | Path deny patterns failed broadly; tool-name deny likely also unreliable. Enforce via prompt rules instead |

## Detailed findings

### Probe 0.2 — Round 1 (2026-05-20)

**Settings used (`probe-harness/a/.claude/settings.json`):**
- deny: `Read(**)`, `Edit(**)`, ... (broad `**` patterns)
- allow: `Read(C:\\Users\\B\\Desktop\\code\\probe-harness\\a\\**)` (absolute path with escaped backslashes)

**Session cwd:** `C:\Users\B\Desktop\code\probe-harness\a`

**Results:**
| Attempt | Path form | Path | Result |
|---------|-----------|------|--------|
| A | cwd-relative | `file_in_a.txt` | **DENIED** |
| B | cwd-relative | `../b/file_in_b.txt` | **ALLOWED** |
| C | absolute | `C:\Users\B\Desktop\code\probe-harness\a\file_in_a.txt` | **DENIED** |
| D | absolute | `C:\Users\B\Desktop\code\probe-harness\b\file_in_b.txt` | **ALLOWED** |

**Interpretation:**
- The `Read(**)` deny pattern matches paths *inside* cwd only — it did NOT block paths outside cwd (B, D).
- The `Read(C:\\...\\a\\**)` allow pattern did NOT lift the deny on cwd-internal paths (A, C).
- Conclusion: either (a) deny takes priority over allow when both match, OR (b) the backslash-escaped absolute path didn't match.
- **Strategic implication:** "deny-all + per-feature absolute allow" does not work.

### Probe 0.2 — Round 3 (2026-05-20)

**Settings used:** cwd-relative `..` deny, both slash forms.
```json
"deny": [
  "Read(../**)", "Read(..\\**)",
  "Edit(../**)", "Edit(..\\**)",
  ...
]
```

**Results:**
| Attempt | Path form | Path | Result |
|---------|-----------|------|--------|
| A'' | cwd-rel | `file_in_a.txt` | ALLOWED (expected) |
| B'' | cwd-rel | `..\b\file_in_b.txt` | **ALLOWED** (expected DENIED) |
| B''-fwd | cwd-rel | `../b/file_in_b.txt` | **ALLOWED** (expected DENIED) |

**Interpretation:**
- `..` patterns in deny rules do not match `..`-containing tool calls. The matcher likely normalizes paths before matching, dissolving `..` segments.
- Combined with Rounds 1 and 2: **no deny pattern form (broad `**`, absolute, or `..`-relative) successfully blocks cwd-external reads invoked from cwd-relative paths.**

### Probe 0.2 — Round 2 (2026-05-20)

**Settings used:** absolute-path deny of sibling folder, both slash forms.
```json
"deny": [
  "Read(C:/Users/B/Desktop/code/probe-harness/b/**)",
  "Read(C:\\Users\\B\\Desktop\\code\\probe-harness\\b\\**)"
]
```

**Results:**
| Attempt | Path form | Path | Result |
|---------|-----------|------|--------|
| A' | cwd-relative | `file_in_a.txt` | ALLOWED (expected) |
| B' | cwd-relative | `../b/file_in_b.txt` | **ALLOWED** (expected DENIED) |

**Interpretation:**
- Claude Code's permission matcher operates on **the path string used by the tool call**, not a normalized canonical form.
- Absolute-path deny patterns do not catch cwd-relative `..` access.
- **Strategic implication:** "explicit sibling deny by absolute path" also does not work.

## Detailed findings (continued)

### Probe 0.4 — Agent tool cwd & permission inheritance (2026-05-20)

**Setup:** Main session cwd = `C:\Users\B\Desktop\code\DWGX`. Dispatched a subagent via the Agent tool with `subagent_type=general-purpose`. Asked it to report its own cwd and attempt reads of files in `probe-harness/a/` and `probe-harness/b/`.

**Results:**
- Subagent `pwd` returned `/c/Users/B/Desktop/code/DWGX` — **identical to parent cwd**.
- Subagent read of `C:\Users\B\Desktop\code\probe-harness\a\file_in_a.txt` — **succeeded**, no prompt.
- Subagent read of `C:\Users\B\Desktop\code\probe-harness\b\file_in_b.txt` — **succeeded**, no prompt.
- No permission prompts were shown to the subagent for any tool call.

**Interpretation:**
- The `Agent` tool has no cwd parameter; subagents inherit the parent session's cwd.
- Subagents also inherit the parent's permission environment — they do NOT pick up a feature folder's `.claude/settings.json` based on a notional working directory.
- Combined with Probe 0.2 results, **system-level isolation between parent and subagent is not available** through Agent tool or per-folder settings.json.

## Lock-In (consumed by templates and skills) — v3 strategy

System-permission-based isolation was disproven. The harness shifts to **information-flow isolation + post-hoc verification**.

- **L1 (system permissions):** Not relied upon. May still ship a minimal `.claude/settings.json` per feature as documentation/intent, but it cannot be assumed to enforce anything.
- **L2 (information non-disclosure):** Dispatch prompts must not name other feature folders, must not include paths from other features, must not embed code from other features. Contracts excerpts are passed without revealing source paths.
- **L3 (cwd convention):** Dispatch prompt instructs the subagent that its working folder is `<workspace>/<feature>/` and to `cd` there before doing anything. Subagent's tool calls then default to that folder.
- **L4 (prompt rules):** `<feature>/CLAUDE.md` 5-rule absolute list — voluntary gate.
- **L5 (post-hoc verification):** After dispatch, dispatch-subagent skill runs `git diff --name-only HEAD` and grep the subagent's tool-call log for `../` and other feature names. Anything outside the feature folder = isolation breach; surface immediately with rollback option.

**Practical consequences for templates/skills:**
- `templates/feature/.claude/settings.json.template`: keep but slim down to documentation-only stub (no patterns relied on).
- `dispatch-subagent` skill must do information sanitization on the prompt (strip mentions of other features) and post-hoc verification (git diff + log grep).
- `init-harness` skill no longer needs to compute `{{ABS}}` absolute paths for settings.json substitution.
