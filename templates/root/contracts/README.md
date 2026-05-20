# Contracts

Inter-feature interface specifications. **Orchestrator-only edits.** Subagents read these but never write.

- `_ownership.md` — who publishes what, who consumes what
- `CHANGELOG.md` — interface changes over time
- `<feature>.md` — the interface a feature exposes

To request a change, a subagent writes to its own `STATUS.md` Publish Requests section. The orchestrator edits the contract file and appends a CHANGELOG entry.

When the orchestrator dispatches a subagent, it passes contracts as **stripped excerpts without source attribution** — the subagent never learns which other feature publishes which interface.
