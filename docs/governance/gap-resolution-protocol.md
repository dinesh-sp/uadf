# Cross-Phase Gap Detection, Escalation, and Recovery

Applies to Phases 0–7 for ambiguities, uncovered cases, unexpected failures, conflicting instructions, or missing decisions.

1. **Detect:** Any agent logs evidence, impact, severity, and current phase in `docs/tracking/gap-register.md`.
2. **Classify:** Beta checks approved requirements/decisions and identifies root cause and decision authority.
3. **Local fix:** Current owner resolves only if clearly within approved scope and permissions.
4. **Direct route:** Otherwise route to the **responsible phase**, not automatically through every preceding phase: requirements → 1, architecture → 2, task ambiguity → 3, code → 4, validation → 5, review → 6, foundation/standards → 0.
5. **Alpha decision:** Material scope, architecture, standards, security/data risk, destructive operations, or unresolved business choices require Beta options + recommendation and explicit Alpha approval.
6. **Repair:** Update decisions/briefs, implement authorized correction, test affected behavior, independently review.
7. **Close and resume:** Record evidence and resolution, then resume from the appropriate phase.

Stop only affected work for blockers; independent tasks may continue safely. Do not retry endlessly: after a repeated failed attempt or no new evidence, escalate. Never mark unresolved blockers PASS.
