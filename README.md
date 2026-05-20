# DWGX — Orchestrator-Subagent Harness Templates

Template source for the harness skills installed at `~/.claude/skills/`:
- `/brainstorm-harness` — deeply explore the problem before bootstrapping; writes PRODUCT.md
- `/init-harness` — bootstrap an empty folder into a harnessed workspace (consumes PRODUCT.md if present)
- `/add-feature` — add a new feature folder to an existing workspace
- `/dispatch-subagent` — dispatch isolated subagent work with logging and post-hoc verification
- `/upgrade-harness` — migrate a workspace forward when these templates evolve

This repo holds the **templates** (`templates/root/`, `templates/feature/`) and the **design + plan + probe docs** (`docs/superpowers/`).

The skills live in `~/.claude/skills/` separately; they reference this repo by absolute path. See `docs/superpowers/specs/2026-05-20-harness-design.md` for the design (v3 — information-flow isolation, not system permissions).

## Evolving the templates
1. Edit files under `templates/`.
2. Bump `templates/version.json`.
3. Add a CHANGELOG entry in this README (below).
4. In existing workspaces, run `/upgrade-harness` to pull the change.

## Template Changelog
- **0.2.1** (2026-05-20) — Risk Register section appended to ORCHESTRATOR.md template
- **0.2.0** (2026-05-20) — commit-after-dispatch hard rule added to orchestrator CLAUDE.md
- **0.1.0** (2026-05-20) — initial release

## Commit attribution policy

Claude Code's environment classifier in this workspace blocks `Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>` trailers as impersonation / non-existent-model attribution. Commits in this repo and in workspaces it bootstraps therefore omit the trailer entirely. The skill bodies and any subagent-generated commit messages should not include Co-Authored-By lines unless the user has explicitly authorized a different attribution string for their environment.

## Installing the skills

The skills live at `skills/<name>/SKILL.md` in this repo. To use them with Claude Code, copy or symlink them into `~/.claude/skills/`:

### Windows (PowerShell)
```powershell
$src = "C:\Users\B\Desktop\code\DWGX\skills"
$dst = "$env:USERPROFILE\.claude\skills"
New-Item -ItemType Directory -Path $dst -Force | Out-Null
Get-ChildItem $src | ForEach-Object {
  Copy-Item $_.FullName -Destination "$dst\$($_.Name)" -Recurse -Force
}
```

### macOS / Linux (bash)
```bash
mkdir -p ~/.claude/skills
cp -r ./skills/* ~/.claude/skills/
```

After copying, restart any open Claude Code sessions so the skills are loaded.
