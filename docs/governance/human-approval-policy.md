# Alpha Approval Policy

## Explicit approval required
- Initial project foundation and Phase 1 requirements.
- Phase 0.5 development standards and Phase 2.3 architecture selection.
- Backend engineering standards (Phase 4) and Frontend engineering standards (Phase 5) selection.
- New features, material scope/behavior changes, major refactoring or corrections.
- Changes to approved standards/architecture; material database, security, or compatibility risks.
- Destructive actions, high-risk data changes, and Git operations when not previously authorized.
- Final acceptance in Phase 7.
- Workflow safeguard exceptions (Phase 9).
- Engineering quality gate exceptions (Phase 10).

## No repeated approval for
Minor bug fixes, small refactors, and rerunning tests **within already approved boundaries**, provided they do not change behavior, risk, or approved decisions materially.

## Approval request format
Beta supplies problem, verified/uncertain cause, affected scope, 2–3 options when meaningful, benefits, trade-offs, risks, recommendation, and exact decision requested. Alpha may approve, reject, or modify. Silence is never consent.

Record approval ID, linked requirement/task/change IDs, decision, conditions, date/reference, and affected files in `docs/decisions/human-approvals.md`. Block affected implementation until approval is recorded.

## Approval Escalation & Timebox
- **Standard Approval:** Alpha responds within 2 business days
- **Urgent Approval (P0/P1 bugs, production incidents):** Alpha responds within 4 hours
- **Escalation:** If Alpha unavailable, Beta escalates per gap-resolution-protocol.md
- **Auto-Escalation:** After timebox expires, Beta logs in gap-register.md and routes to Alpha's delegate
- **No Auto-Approval:** Silence is never consent; implementation remains blocked

## Safeguard: Approval Traceability (Phase 9, Safeguard 6)
Every material change must link to an explicit Alpha approval ID before implementation. AI recommendations are not approvals. Rejected and superseded decisions are recorded without deleting history.