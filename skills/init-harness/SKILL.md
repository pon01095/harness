---
name: init-harness
description: Bootstrap an empty folder into an orchestrator-subagent harness workspace. Use when starting a new project from scratch and you want the harness structure (orchestrator + feature folders + contracts + dispatch logging) installed.
---

# /init-harness

Bootstrap the current empty folder into a harnessed multi-feature workspace.

## Preconditions

- `cwd` is empty, or contains only a `.git/` folder, **or contains only a `.git/` folder plus a `PRODUCT.md` file** (the output of `/brainstorm-harness`). If anything else is present, abort and list what's there — do NOT overwrite.
- Template source is reachable. **`<TEMPLATE_SOURCE>` is the absolute path** `C:/Users/B/Desktop/code/DWGX` (this skill is hard-coded to that location because once installed at `~/.claude/skills/init-harness/`, relative resolution back to DWGX is impossible). Verify that `<TEMPLATE_SOURCE>/templates/version.json` exists; if not, abort with the message: "Template source not found at `C:/Users/B/Desktop/code/DWGX/templates/`. If DWGX has moved, edit this SKILL.md and re-install."
- **If `PRODUCT.md` exists in cwd**, read it. The brainstorm has already happened; this skill will use the PRODUCT.md content as default answers for the Step 1 dialog. The user still confirms (especially feature splits — see Step 1 below).

## Step 1 — Dialog

Walk the user through these questions one at a time. After each answer, paraphrase back to confirm before moving on.

### Step 1.0 — If PRODUCT.md exists, pre-fill from it

If `PRODUCT.md` is present in cwd, read it before asking anything and seed defaults from it:

- `{{PROJECT_NAME}}` default ← the `<name>` from the `# Product: <name>` heading. If `<name>` is `TBD — set in /init-harness`, ask the user for the name now (this is the only resolution path for the TBD placeholder). After the user supplies it, rewrite the `# Product:` heading in `PRODUCT.md` to use the new name before proceeding.
- `{{GOAL}}` default ← the one-sentence statement under `## Problem`.
- Show the user:

  > "PRODUCT.md detected. Confirmed values:
  > - Project: `<name>`
  > - Goal: `<problem>`
  >
  > Proceed with these? (yes / edit)"

  On `edit`, let the user override either value before proceeding. On `yes`, advance to Step 1.1.

### Step 1.1 — Initial features (with PRODUCT.md as context when present)

When `PRODUCT.md` is present, **propose** an initial feature split based on its content — do not ask the user to invent features cold. Specifically:

- Read `PRODUCT.md`'s `## Scenarios`, `## Ideal Experience`, and `## MVP Scope` (the **In v1** subsection).
- Identify candidate features by **responsibility separation**. Typical patterns:
  - A clear "what the user sees" feature (UI / rendering / presentation).
  - A clear "what stores data" feature (storage / persistence / state).
  - A clear "what does the work" feature (domain logic / orchestration / processing).
  - A clear "what talks to the outside world" feature (API / integrations / I/O), when relevant.

  Avoid splitting along technical layers (front/back/middle) if the responsibility is the same — the harness is about responsibility isolation, not architectural layering.

- Propose **2–4 features**. For each, capture:
  - name (kebab-case, becomes the folder name and `{{FEATURE}}` substitution)
  - one-line responsibility
  - what it explicitly does NOT do (out-of-scope)
  - which other features (if any) it depends on (consumes contracts from)

- Present the proposal:

  > "Proposed feature split based on PRODUCT.md:
  > - `<name1>`: `<responsibility>` (out of scope: `<oos>`)
  > - `<name2>`: ...
  >
  > Accept, modify, or start over?"

- On `accept`, advance to Step 1.2. On `modify`, take the user's edits and re-present. On `start over`, fall through to the manual question flow below as if PRODUCT.md were not present (but keep the PRODUCT.md content available as context).

If `PRODUCT.md` is **not** present in cwd, run the original dialog (no proposal — ask the user cold):

1. **Project name** — kebab-case identifier used as `{{PROJECT_NAME}}` (e.g. `demo-todo`).
2. **Goal** — one sentence about what this project builds.
3. **Initial features** — propose 2-4 features based on the goal. For each, capture:
   - name (kebab-case, becomes the folder name and `{{FEATURE}}` substitution)
   - one-line responsibility
   - what it explicitly does NOT do (out-of-scope)
   - which other features (if any) it depends on (consumes contracts from)

### Step 1.2 — Iterate and graph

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

8. **Preserve PRODUCT.md as workspace-root artifact** (only if it existed in cwd before bootstrap). `PRODUCT.md` is already in cwd from `/brainstorm-harness`; it is now part of the bootstrapped workspace state alongside `ORCHESTRATOR.md` and `CLAUDE.md`. Do not delete or move it. Additionally, append a one-line entry to `contracts/CHANGELOG.md`:

   ```
   <YYYY-MM-DD>: workspace bootstrapped from PRODUCT.md (see file).
   ```

9. **Commit.** `git add -A && git commit -m "init harness for <project-name>"`.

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
