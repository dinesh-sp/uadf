# Approved Decision Reuse

Phase 0.5 development standards and Phase 2.3 architecture are normally selected once per application.

Before new work, Beta checks existing approvals and applies them without re-running full option comparisons. Reopen only when a relevant new constraint, technology, risk, or material change invalidates the decision.

When reopening: identify the original decision, what changed, affected tasks/tests, options, recommendation, and Alpha approval request. Record a superseding decision and update configuration. No automatic approval by AI.

## Persistent State (Phase 8)
Store the following persistently in repository Markdown files:
- Requirements
- Approvals
- Architecture decisions
- Technology decisions
- Task instructions
- Task status
- Implementation reports
- Review results
- Blockers
- Session handoffs (`templates/session-handoff-template.md`)
- Verified checkpoints (`templates/checkpoint-record-template.md`)
- Project registry (`templates/project-registry-template.md`)
- Next actions

Repository Markdown files are the source of truth. Use progressive context loading. Do not read every Markdown file unnecessarily.