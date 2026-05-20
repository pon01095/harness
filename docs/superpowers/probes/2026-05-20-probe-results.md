# Probe Results — Harness Design Open Questions

**Date:** 2026-05-20
**Workspace:** `C:\Users\B\Desktop\code\probe-harness\`

Each row corresponds to one of the spec §7 open questions. Filled in as probes are run.

| # | Question | Verdict | Working Pattern |
|---|----------|---------|-----------------|
| 0.2 | deny `Read(**)` + absolute-path allow ordering | | |
| 0.3 | parent + child `.claude/settings.json` merge | | |
| 0.4 | Agent tool cwd behavior | | |
| 0.5 | PowerShell `Get-Content`/`Get-ChildItem` deny pattern matching | | |
| 0.6 | `Agent(*)` deny blocks subagent re-spawn | | |

## Lock-In (consumed by templates and skills)

> Filled in by Task 0.7 after all probes complete.

- **Path pattern syntax used in deny/allow:** TBD
- **Path prefix style for allow rules:** TBD (`C:\\...` backslash | `C:/...` forward slash | other)
- **Per-feature `.claude/settings.json` honored for subagents?** TBD
- **If no, fallback strategy:** TBD
- **Agent re-spawn blocked by `Agent(*)` deny?** TBD
- **PowerShell deny patterns confirmed:** TBD
- **Cross-platform Bash deny patterns rejected:** TBD
