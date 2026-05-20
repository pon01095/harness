---
name: init-harness
description: Bootstrap an empty folder into an orchestrator-subagent harness workspace. Use when starting a new project from scratch and you want the harness structure (orchestrator + feature folders + contracts + dispatch logging) installed.
---

# /init-harness

Bootstrap the current empty folder into a harnessed multi-feature workspace.

## Preconditions

- `cwd` is empty, or contains only a `.git/` folder. If anything else is present, abort and list what's there — do NOT overwrite.
- Template source is reachable. **`<TEMPLATE_SOURCE>` is the absolute path** `C:/Users/B/Desktop/code/DWGX` (this skill is hard-coded to that location because once installed at `~/.claude/skills/init-harness/`, relative resolution back to DWGX is impossible). Verify that `<TEMPLATE_SOURCE>/templates/version.json` exists; if not, abort with the message: "Template source not found at `C:/Users/B/Desktop/code/DWGX/templates/`. If DWGX has moved, edit this SKILL.md and re-install."

## Step 1 — Dialog

Walk the user through these questions one at a time. After each answer, paraphrase back to confirm before moving on.

1. **Project name** — kebab-case identifier used as `{{PROJECT_NAME}}` (e.g. `demo-todo`).
2. **Goal** — one sentence about what this project builds.
3. **Initial features** — propose 2-4 features based on the goal. For each, capture:
   - name (kebab-case, becomes the folder name and `{{FEATURE}}` substitution)
   - one-line responsibility
   - what it explicitly does NOT do (out-of-scope)
   - which other features (if any) it depends on (consumes contracts from)
4. **Iterate** — show the proposed feature list and ask the user to confirm, edit, or restart. Loop until they approve.
5. **Dependency graph** — summarize the consume/produce arrows derived from the dialog (e.g. `ui -> api -> store`).

## Step 2 — Plan output

Print a summary:

- Project: `<name>`
- Goal: `<sentence>`
- Features: `<list with one-liners and out-of-scope notes>`
- Graph: `<arrows>`

Ask the user: "Proceed with init? (yes/no)". On `no`, return to Step 1. On `yes`, proceed to Step 3.

## Step 3 — Bootstrap actions

Perform these in order. If any step fails, halt and report what was done so far so the user can clean up.

1. **Initialize git.** `git init` in cwd. Write a `.gitignore` containing the single line `.harness/dispatches/*.tmp` (so half-written dispatch logs do not get committed).

2. **Copy `templates/root/` into cwd.** Recursively copy every file and directory from `<TEMPLATE_SOURCE>/templates/root/` into cwd. For each file whose name ends in `.template`, perform token substitution before writing, then strip the `.template` suffix from the destination name. Substitutions:
   - `{{PROJECT_NAME}}` → project name from dialog
   - `{{DATE}}` → current ISO date (e.g. `2026-05-20`)
   - `{{TEMPLATE_VERSION}}` → `version` field read from `<TEMPLATE_SOURCE>/templates/version.json`
   - `{{TEMPLATE_SOURCE}}` → the absolute path of `<TEMPLATE_SOURCE>` (the DWGX repo root)

   Non-`.template` files are copied verbatim.

3. **Per-feature scaffold.** For each feature from the dialog, recursively copy `<TEMPLATE_SOURCE>/templates/feature/` into `<cwd>/<feature>/`. Apply substitution to every `.template` file:
   - `{{FEATURE}}` → this feature's name
   - `{{DATE}}` → current ISO date
   - `{{TEMPLATE_VERSION}}` → from `templates/version.json`
   - `{{TEMPLATE_SOURCE}}` → DWGX absolute path

   Strip `.template` suffixes after substitution.

4. **Fill in `ORCHESTRATOR.md`.**
   - Feature Matrix: one row per feature with columns `Feature | Responsibility | Status | Last Dispatch`. Initial status is `pending`, initial last dispatch is `-`.
   - Dependency Graph: paste the arrows agreed during the dialog inside the fenced block.
   - Token Budget: one row per feature, cumulative = `0`, last dispatch = empty. Keep the `**Total**` row at the bottom (= 0).

5. **Fill in `contracts/_ownership.md`.** One row per feature with columns `Contract | Published By | Consumed By`. `Published By` is the feature itself; `Consumed By` is the comma-separated list of features that depend on this one (derived from the dependency graph).

6. **Stub `contracts/<feature>.md`.** For each feature, write a file containing exactly:

   ```markdown
   # Contract: <feature>

   <!-- TBD — orchestrator fills as work proceeds -->
   ```

7. **Final substitution sweep.** Search the entire workspace for any leftover `{{` token. If any match exists, abort and report the file + token — every `.template` must be fully resolved.

8. **Commit.** `git add -A && git commit -m "init harness for <project-name>"`.

## Step 4 — Report

Print to the user:

- A tree-style list of folders/files created (top-level only is fine).
- The current `ORCHESTRATOR.md` Feature Matrix.
- Suggested next step: `Use /dispatch-subagent <feature> "<task>" to start work on a feature.`

## Failure modes

- **cwd not empty** → abort with directory listing; do not delete anything.
- **Template source missing** → abort with the expected path (`<DWGX>/templates/version.json`).
- **Leftover `{{TOKEN}}` after substitution** → abort, list each offending file + token, leave the partial workspace in place so the user (or skill author) can inspect.
- **`git init` or `git commit` fails** → report the git error verbatim; the substituted files are already written, the user can recover manually.
