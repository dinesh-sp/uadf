# Universal AI Development Framework (UADF) v2.6

A reusable, technology-neutral workflow for human-directed AI-assisted application development. It covers planning, implementation, testing, review, and acceptance. **CI/CD and automated deployment are out of scope.**

## Roles
- **Alpha:** Owns business decisions, approves major changes and final acceptance.
- **Beta:** Clarifies, proposes options, plans, coordinates, and independently reviews.
- **Gamma:** Implements approved tasks, tests, fixes defects, and reports evidence.

## Phases
0. Project initialization (usually once per application)
1. Requirement clarification
2. Analysis and architecture design
3. Task planning and handoff
4. Development and implementation
5. Testing, validation, and refinement
6. Independent review and quality assurance
7. Final review and closure
8. Persistent state and session recovery
9. Workflow safeguards
10. Engineering quality gates
11. Documentation updates
12. Validation and final report

## Key Templates
- `templates/task-brief-template.md` — Task definition (Phase 3)
- `templates/implementation-prompt-template.md` — Beta→Gamma handoff (Phase 3.7)
- `templates/implementation-report-template.md` — Gamma self-review (Phase 4.8)
- `templates/validation-report-template.md` — Gamma validation (Phase 5.9)
- `templates/review-report-template.md` — Beta independent review (Phase 6.8)
- `templates/approval-request-template.md` — Alpha approval requests
- `templates/gap-report-template.md` — Gap reporting
- `templates/bug-report-template.md` — Bug decomposition
- `templates/session-handoff-template.md` — Session recovery (Phase 8)
- `templates/checkpoint-record-template.md` — Verified checkpoints (Safeguard 3)
- `templates/project-registry-template.md` — Multi-project management (Phase 8)
- `templates/ownership-map-template.md` — Concurrent session coordination (Safeguard 4)
- `templates/migration-checklist-template.md` — Framework migration (Safeguard 12)
- `templates/requirement-template.md` — Requirements
- `templates/project-initialization-template.md` — Project setup
- `templates/architecture-proposal-template.md` — Architecture proposals

## How to use
1. Read `AGENTS.md` and `PROJECT-CONFIG.md`.
2. For a new application, complete Phase 0 and record Alpha-approved decisions.
3. For a feature, start at Phase 1; reuse prior standards and architecture unless a material change requires approval.
4. Read only the active phase document and its relevant governance/standards references.
5. Record approvals in `docs/decisions/human-approvals.md`, checkpoints in `docs/tracking/phase-checkpoints.md`, and evidence in `docs/tracking/checkpoint-evidence.md`.
6. Prepare task briefs from `templates/task-brief-template.md`; move each task between `tasks/` status folders without duplicate active copies.
7. Escalate gaps according to `docs/governance/gap-resolution-protocol.md`.
8. Close only after review and explicit Alpha acceptance.

## Reuse model
Framework rules remain generic. Populate `PROJECT-CONFIG.md` and project-specific records separately for each application. Do not copy another application's secrets, assumptions, or approvals.

## Pilot validation
Trial the framework on a small application; record contradictions, excessive document loading, and missed checkpoints before proposing version changes.