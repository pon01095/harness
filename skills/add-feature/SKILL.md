---
name: add-feature
description: Add a new feature folder to an existing harness workspace. Use when the orchestrator and user agree to add a new domain to a workspace that was bootstrapped by /init-harness.
---

# /add-feature

Extend an already-bootstrapped harness workspace with one additional feature folder.

## Preconditions

- `cwd` is a harness workspace — `.harness/version.json` must exist. If not, abort and suggest `/init-harness`.
- The proposed feature folder must NOT already exist. If it does, abort and suggest a different name.
- Template source is reachable. Resolve `<TEMPLATE_SOURCE>` the same way `/init-harness` does: read `.harness/version.json`'s `template_source` field. If that path no longer exists, abort with the expected location.

## Step 1 — Dialog

Ask the user, one at a time:

1. **Feature name** (kebab-case). Reject if a folder of that name already exists in cwd.
2. **Responsibility** — one line.
3. **Out of scope** — what this feature explicitly does NOT do.
4. **Consumes** — which existing features' contracts does it consume? (zero or more)
5. **Consumed by** — which existing features (or planned features) will consume this one's contract? (zero or more)

Echo the answers back and ask for confirmation before proceeding.

## Step 2 — Apply

In order:

1. **Copy `templates/feature/` into `<cwd>/<feature>/`.** Recursively copy from `<TEMPLATE_SOURCE>/templates/feature/`, **including hidden subdirectories such as `.claude/`** (do not skip dot-prefixed folders). The full source tree to mirror is:
   ```
   templates/feature/
     CLAUDE.md.template
     SPEC.md.template
     STATUS.md.template
     .claude/
       README.md
       settings.json.template
   ```
   Apply substitution to every `.template` file:
   - `{{FEATURE}}` → the new feature name
   - `{{DATE}}` → current ISO date
   - `{{TEMPLATE_VERSION}}` → from `<TEMPLATE_SOURCE>/templates/version.json`
   - `{{TEMPLATE_SOURCE}}` → DWGX absolute path

   Strip `.template` suffixes after substitution. **Verify the destination contains both `<feature>/CLAUDE.md` AND `<feature>/.claude/settings.json` AND `<feature>/.claude/README.md` before proceeding.**

2. **Append a row to `ORCHESTRATOR.md` Feature Matrix.** New row: `| <feature> | <responsibility> | pending | - |`.

3. **Append a row to `ORCHESTRATOR.md` Token Budget.** Insert before the `**Total**` row: `| <feature> | 0 | |`.

4. **Update `contracts/_ownership.md`.** Append a row: `| <feature>.md | <feature> | <consumed-by list or "-"> |`. Also, for each existing `Consumes` target, append `<feature>` to that target's `Consumed By` column.

5. **Create stub `contracts/<feature>.md`.** Contents:

   ```markdown
   # Contract: <feature>

   <!-- TBD — orchestrator fills as work proceeds -->
   ```

6. **Append CHANGELOG entry.** Prepend (newest at top) a line to `contracts/CHANGELOG.md`: `- <ISO date>: feature <feature> added`.

7. **Token sweep.** Search the new `<feature>/` folder for any leftover `{{` token. If any match, abort and report.

8. **Commit.** `git add -A && git commit -m "add feature: <feature>"`.

## Step 3 — Report

- List files created under `<cwd>/<feature>/`.
- Show the new ORCHESTRATOR.md Feature Matrix row.
- Suggested next step: `Use /dispatch-subagent <feature> "<initial task>" to begin work.`

## Failure modes

- **Workspace not bootstrapped** (`.harness/version.json` missing) → abort, suggest `/init-harness`.
- **Feature folder already exists** → abort, suggest a different name.
- **Template source missing** → abort with the expected path.
- **Leftover `{{TOKEN}}` after substitution** → abort with file + token, leave partial scaffold for inspection.
- **Git commit fails** → report verbatim; the files exist on disk, the user can stage manually.
