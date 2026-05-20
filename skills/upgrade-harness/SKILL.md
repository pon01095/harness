---
name: upgrade-harness
description: Migrate a harnessed workspace forward when DWGX templates have changed. Use when /init-harness or the template files have been updated and you want existing workspaces to pick up the changes.
---

# /upgrade-harness

Migrate the current workspace from its bootstrapped template version to the latest version in the DWGX template source, with conflict handling for files the user has locally modified.

## Preconditions

- `cwd` is a harnessed workspace — `.harness/version.json` must exist. If not, abort.
- Template source is reachable. Read `template_source` from `.harness/version.json` and verify that `<template_source>/templates/version.json` exists. If not, abort with the expected path.
- **Workspace must be git-clean.** Run `git status --porcelain`; if any uncommitted changes exist, abort and instruct the user to commit or stash first. (This guarantees a clean rollback target if the upgrade is cancelled mid-flight.)

## Step 1 — Read versions

- **Current:** `harness_version` field from `.harness/version.json`.
- **Latest:** `version` field from `<template_source>/templates/version.json`.

If they are equal, print `Already on latest template version (<version>). Nothing to do.` and exit cleanly.

## Step 2 — Compute the file-by-file diff

For each file currently in `<template_source>/templates/` (root and feature trees), determine its state relative to the workspace:

1. **Identify the workspace counterpart.** For `templates/root/<path>`, the workspace copy is at `<workspace>/<path>` (stripping `.template` suffix if present). For `templates/feature/<path>`, every existing feature folder has a copy at `<workspace>/<feature>/<path>` (again stripping `.template`).

2. **Compute the expected content.** If the template file ends in `.template`, apply substitution using the workspace's stored values:
   - `{{PROJECT_NAME}}` → read from `ORCHESTRATOR.md` title line
   - `{{FEATURE}}` → the feature folder name (for feature templates)
   - `{{DATE}}` → leave the workspace's existing date in place; do NOT rewrite to today
   - `{{TEMPLATE_VERSION}}` → the new version (this WILL change in `.harness/version.json`)
   - `{{TEMPLATE_SOURCE}}` → unchanged from the workspace's existing value

3. **Classify each file into one of four states:**
   - **safe-update** — workspace file is identical to the previous-version template's expected content, and the new-version template differs. The file can be overwritten without losing user work.
   - **no-op** — workspace file already matches the new-version expected content. Skip.
   - **additive-merge** — workspace file has user edits AND the new template adds new content, but the new content has **no line-level overlap** with the user's edits. Typical case: a new section appended at the end of a file the user has modified higher up. Apply the additive change automatically; surface the reasoning to the user in the report ("classified as additive-merge: <new lines> appended to <region>, no overlap with user edits at <region>"). User local content is preserved verbatim.
   - **conflict** — workspace file differs from the previous-version expected content AND the new-version template's changes touch overlapping lines/regions. Needs explicit user decision.

   For the previous-version baseline, use the simplification: if the current workspace file differs from the new template, AND the workspace file is also not what the new template substitution would produce, *check whether the diff is purely additive with no overlap*; if yes, classify as additive-merge; otherwise, classify as conflict (i.e., be conservative — when in doubt, ask).

## Step 3 — Present plan to user

Print a structured plan:

```
Upgrade from <current-version> -> <new-version>

Safe updates (<count>):
  - <path>

Additive merges (<count>) — auto-applied with reasoning shown:
  - <path>: <one-line summary of what's added and where>

No-op (<count>):
  - <path>

Conflicts (<count>) — need your decision:
  - <path>

Proceed? (yes / no / show-diffs)
```

If `no`, exit. If `show-diffs`, print a unified diff for each safe-update and each conflict, then re-prompt.

For each conflict, after the user confirms `yes`, walk through them one at a time:

```
Conflict: <path>

--- workspace (your version) ---
<contents>
--- new template (would replace) ---
<contents>

Choose: [a]ccept new | [k]eep local | [m]anual merge (opens editor — orchestrator will pause)
```

Record the choice. On `manual merge`, the skill cannot drive an editor — instead, write the new-template content to `<path>.new` next to the workspace file and instruct the user to merge by hand, then resume.

## Step 4 — Apply

In order:

1. For each **safe-update**, overwrite the workspace file with the new substituted content.
2. For each **conflict** with choice `accept new`, overwrite with the new substituted content.
3. For each **conflict** with choice `keep local`, do nothing to the file.
4. For each **conflict** with choice `manual merge`, write `<path>.new` and continue (the user merges later).
5. Update `.harness/version.json`:
   - Set `harness_version` to the new version.
   - Append a new entry to the `applied_upgrades` array:
     ```json
     {
       "from": "<old-version>",
       "to": "<new-version>",
       "date": "<ISO date>",
       "summary": "<count safe-update, count conflict-accepted, count conflict-kept, count manual-merge-pending>"
     }
     ```

6. **Commit.** `git add -A && git commit -m "upgrade harness to <new-version>"`.

## Step 5 — Report

Print to the user:

- Files overwritten with new template: `<count>` (list).
- Files kept as local version: `<count>` (list).
- Files awaiting manual merge: `<count>` (list of `<path>.new` files).
- New `.harness/version.json` summary.
- If any features had behavior-affecting changes (e.g. CLAUDE.md rules), suggest re-reading those in the orchestrator session.

## Failure modes

- **Workspace not bootstrapped** (`.harness/version.json` missing) → abort.
- **Template source missing** → abort with the expected path.
- **Workspace not git-clean** → abort, instruct user to commit or stash. Do not proceed.
- **User cancels mid-conflict** → roll back by `git checkout -- .` (only safe because Step 0 verified clean state); print rollback confirmation. Note: this destroys any partial overwrites done before cancellation, which is intentional.
- **Already on latest version** → print and exit cleanly (not an error).
- **Substitution leaves a `{{TOKEN}}` in any new file** → abort with file + token, roll back via `git checkout -- .`.
