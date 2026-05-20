# .claude/ for feature folder

`settings.json` is intentionally empty (`{"permissions": {}}`). This is documented behavior, not a missing config.

## Why empty

Phase 0 probes (see `<workspace>/docs/superpowers/probes/` or the DWGX repo) showed that Claude Code's permission deny/allow patterns do not enforce per-feature isolation as we originally hoped. The Agent tool does not provide cwd or permission isolation between parent and subagent either.

Isolation in this harness is enforced by:
1. Information non-disclosure in dispatch prompts (orchestrator never names other features)
2. Prompt rules in `../CLAUDE.md` (5 absolute rules)
3. Post-hoc verification in the `dispatch-subagent` skill (git diff + log scan)

Adding deny/allow patterns here would be misleading — they wouldn't actually enforce anything. The file is kept as a placeholder so the directory structure is consistent and a future Claude Code version that *does* support our needs would have a place to land config.
