# Alpha Approval Policy

## Explicit approval required
- Initial project foundation and Phase 1 requirements.
- Phase 0.5 development standards and Phase 2.3 architecture selection.
- New features, material scope/behavior changes, major refactoring or corrections.
- Changes to approved standards/architecture; material database, security, or compatibility risks.
- Destructive actions, high-risk data changes, and Git operations when not previously authorized.
- Final acceptance in Phase 7.

## No repeated approval for
Minor bug fixes, small refactors, and rerunning tests **within already approved boundaries**, provided they do not change behavior, risk, or approved decisions materially.

## Approval request format
Beta supplies problem, verified/uncertain cause, affected scope, 2–3 options when meaningful, benefits, trade-offs, risks, recommendation, and exact decision requested. Alpha may approve, reject, or modify. Silence is never consent.

Record approval ID, linked requirement/task/change IDs, decision, conditions, date/reference, and affected files in `docs/decisions/human-approvals.md`. Block affected implementation until approval is recorded.
