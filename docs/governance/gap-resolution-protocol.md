# Cross-Phase Gap Detection, Escalation, and Recovery

Applies to Phases 0–12 for ambiguities, uncovered cases, unexpected failures, conflicting instructions, or missing decisions.

1. **Detect:** Any agent logs evidence, impact, severity, and current phase in `docs/tracking/gap-register.md`. Use `templates/gap-report-template.md` (GAP-___).
2. **Classify:** Beta checks approved requirements/decisions and identifies root cause and decision authority.
3. **Local fix:** Current owner resolves only if clearly within approved scope and permissions.
4. **Direct route:** Otherwise route to the **responsible phase**, not automatically through every preceding phase: requirements → 1, architecture → 2, task ambiguity → 3, code → 4, validation → 5, review → 6, foundation/standards → 0, persistent state → 8, safeguards → 9, quality gates → 10, documentation → 11, final validation → 12.
5. **Alpha decision:** Material scope, architecture, standards, security/data risk, destructive operations, or unresolved business choices require Beta options + recommendation and explicit Alpha approval (see `templates/approval-request-template.md`).
6. **Repair:** Update decisions/briefs, implement authorized correction, test affected behavior, independently review.
7. **Close and resume:** Record evidence and resolution, then resume from the appropriate phase.

Stop only affected work for blockers; independent tasks may continue safely. Do not retry endlessly: after a repeated failed attempt or no new evidence, escalate. Never mark unresolved blockers PASS.

## Bug Handling
When Alpha provides a Bug (per AGENTS.md Phase 7):
1. Beta creates `templates/bug-report-template.md` (BUG-___)
2. Logs in gap-register.md (GAP-___) with root cause analysis
3. Performs Phase 7 decomposition (14 steps) on the bug
4. If material fix needed: prepares approval request → Alpha decides
5. Creates task briefs for fix implementation

## Safeguard: Interrupted Task Recovery (Phase 9, Safeguard 3)
When work is interrupted, record the exact checkpoint per `templates/checkpoint-record-template.md` (CHK-___):
- Current phase and activity ID
- Task ID and step
- Evidence recorded so far
- Git branch and commit
- Open gaps and blockers
- Active approvals and decisions

On resume: verify repository state and current decisions before continuing; do not repeat prior approvals without a material trigger. Do not invent results or claim access to unavailable files. Never automatically repeat interrupted work.

## Safeguard: Failed Implementation Recovery (Phase 9, Safeguard 9)
After a failed implementation attempt, record the failure evidence, analyze root cause, and present Beta recommendation with options before retry. Do not retry the same approach without modification. Escalate after repeated failures.