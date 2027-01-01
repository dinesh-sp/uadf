# Phase 8: Persistent State and Session Recovery

**Lead:** Beta

## Entry
Read approved scope, relevant decisions, `AGENTS.md`, and project configuration. Confirm prerequisites and any blocking gaps.

## Activities and Checkpoints

| ID | Activity | Responsible | Checkpoint | Evidence |
|---|---|---|---|---|
| 8.1 | Initialize project registry (if multi-project) | Beta | Registry structure defined per template | `templates/project-registry-template.md` |
| 8.2 | Record session handoff | Beta | All persistence fields captured per template | `templates/session-handoff-template.md` |
| 8.3 | Verify authoritative state sync | Beta | No drift between session and repo | Sync report |
| 8.4 | Validate AGENTS.md bootstrap | Beta | Entry point valid, references current | Validation log |
| 8.5 | Record verified checkpoint | Beta | Checkpoint record complete per template | `templates/checkpoint-record-template.md` |
| 8.6 | Resume from last verified checkpoint | Beta | Phase, task, approvals, gaps identified | Resume log |

## Exit Gate
Session state fully synchronized; active phase, task, approvals, and blockers identified; ready to proceed from last verified checkpoint.

## Exception Handling
Use `docs/governance/gap-resolution-protocol.md`. Route issues directly to the responsible phase; stop affected work when a material decision is pending. Record PASS/FAIL/PENDING/BLOCKED/N/A with evidence. No silent approvals.

## Outputs
Update `docs/tracking/phase-checkpoints.md`, `docs/tracking/checkpoint-evidence.md`, and related task/decision records. Never mark unperformed work complete.

## Persistence Fields (Phase 8)
Store persistently in repository Markdown:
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

## Templates Referenced
- `templates/session-handoff-template.md` — Session handoff record
- `templates/checkpoint-record-template.md` — Verified checkpoint record
- `templates/project-registry-template.md` — Project registry

## Session Recovery Procedure

### First Session (No Active Project)
1. Ask Alpha what project they want to develop
2. Gather requirements
3. Initialize project documentation
4. Create project registry per `templates/project-registry-template.md`
5. Follow approved UADF phases

### Subsequent Sessions (Active Project Exists)
1. Read project registry → identify ACTIVE project
2. Read active project's PROJECT-CONFIG.md
3. Read authoritative project state (decisions, approvals, tracking)
4. Read latest session handoff per `templates/session-handoff-template.md`
5. Read latest verified checkpoint per `templates/checkpoint-record-template.md`
6. Verify repository state matches checkpoint
6. Identify active phase, CR, task
7. Identify pending approvals
8. Check blockers and dependencies
9. Inspect relevant implementation evidence
10. Resume from last verified checkpoint

Do not ask Alpha to repeat previously recorded information.

### Multiple Projects
- Maintain project registry per `templates/project-registry-template.md`
- Exactly one project has ACTIVE status
- Resume the explicitly active project (registry's Active Project ID)
- Ask Alpha only when project selection cannot be determined safely
- Project switch requires Alpha instruction → Beta updates registry

## Safeguards Applied (Phase 9)
- **Safeguard 1:** AGENTS.md bootstrap validation
- **Safeguard 2:** Authoritative state synchronization
- **Safeguard 3:** Interrupted task recovery