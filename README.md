# DWGX — Orchestrator-Subagent Harness Templates

Template source for the harness skills installed at `~/.claude/skills/`:
- `/init-harness` — bootstrap an empty folder into a harnessed workspace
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
- **0.1.0** (2026-05-20) — initial release
