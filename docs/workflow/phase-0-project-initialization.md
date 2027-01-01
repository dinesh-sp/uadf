# Phase 0: Project Initialization

**Lead:** Alpha + Beta

## Entry
Read approved scope, relevant decisions, `AGENTS.md`, and project configuration. Confirm prerequisites and any blocking gaps.

## Activities and Checkpoints

| ID | Activity | Responsible | Checkpoint | Evidence |
|---|---|---|---|---|
| 0.1 | Define application vision | Alpha | Problem, users, and expected outcome stated | Project charter |
| 0.2 | Identify application type | Alpha | Web/mobile/desktop/etc. confirmed | Project config |
| 0.3 | Establish project structure | Beta | Folders fit project and selected technologies | Structure proposal |
| 0.4 | Define AI agent responsibilities | Beta; Alpha approves | Permissions and approval boundaries unambiguous | Approved roles |
| 0.5 | Establish development standards | Beta recommends; Alpha approves | Options, benefits, optional items, and explicit approval recorded | Standards decision |
| 0.6 | Select backend engineering standards | Beta recommends; Alpha approves | Framework, patterns, tools evaluated and approved | Backend standards decision |
| 0.7 | Select frontend engineering standards | Beta recommends; Alpha approves | Framework, patterns, tools evaluated and approved | Frontend standards decision |
| 0.8 | Initialize Git repository | Gamma; Alpha authorizes | Repo and ignore rules verified; no secrets | Repository evidence |
| 0.9 | Define project configuration | Beta; Alpha approves | Choices and constraints documented | PROJECT-CONFIG.md |
| 0.10 | Classify project complexity | Beta recommends; Alpha confirms | Small/Medium/Large and proportional workflow depth agreed | Complexity decision |
| 0.11 | Initialize project registry | Beta | Registry structure defined per template | `templates/project-registry-template.md` |
| 0.12 | Create initial session handoff | Beta | Handoff record per template | `templates/session-handoff-template.md` |

## Exit Gate
Alpha approves the foundation; no unapproved technical commitments.

## Exception Handling
Use `docs/governance/gap-resolution-protocol.md`. Route issues directly to the responsible phase; stop affected work when a material decision is pending. Record PASS/FAIL/PENDING/BLOCKED/N/A with evidence. No silent approvals.

## Outputs
Update `docs/tracking/phase-checkpoints.md`, `docs/tracking/checkpoint-evidence.md`, and related task/decision records. Never mark unperformed work complete.

## Templates Referenced
- `templates/project-registry-template.md` — Project registry (Activity 0.11)
- `templates/session-handoff-template.md` — Initial session handoff (Activity 0.12)
- `templates/project-initialization-template.md` — Project initialization data

## Notes
- Backend standards (Phase 4) and Frontend standards (Phase 5) are selected during Phase 0.5/0.6/0.7 and recorded in `PROJECT-CONFIG.md`.
- Reuse approved standards for routine features; reopen only for material changes with Alpha approval.
- Reference: `docs/standards/backend-engineering-standards.md`, `docs/standards/frontend-engineering-standards.md`