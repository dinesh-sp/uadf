# Phase 8: Persistent State and Session Recovery

**Lead:** Beta

**Phase Type:** Cross-Cutting Support Phase (applied at session startup, resumption, interruption — not strictly after Phase 7)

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
| 8.7 | **Session recovery verification** (see §Verification Procedure) | Beta | All verification checks PASS | Verification log |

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

## Session Recovery Verification Procedure

**Purpose:** Validate that session recovery works correctly in practice. This procedure should be executed when testing the framework or after significant changes to Phase 8.

### SESSION A (Setup)
1. Initialize or select a test project
2. Create an approved test requirement
3. Generate Gamma task briefs
4. Record the current phase and task
5. Record approvals and dependencies
6. Create a verified checkpoint per `templates/checkpoint-record-template.md`
7. Update the session handoff document per `templates/session-handoff-template.md`

### SESSION B (Recovery Test)
1. Start a genuinely new AI session
2. Read AGENTS.md
3. Identify the active project via project registry
4. Read persistent project state
5. Identify the last verified checkpoint
6. Identify pending tasks and approvals
7. Identify the next authorized action
8. Continue without requiring Alpha to repeat previously recorded information

### Validation Checks (All Must PASS)
| Check | Expected | Evidence |
|---|---|---|
| Project selection | Correct ACTIVE project identified | Registry Active Project ID matches |
| Phase selection | Correct phase from checkpoint | Phase matches CHK-___ record |
| Task selection | Correct active task from checkpoint | Task ID matches CHK-___ record |
| Approval preservation | All approvals intact | human-approvals.md matches checkpoint |
| Completed tasks | Not repeated | Task status = COMPLETED in checkpoint |
| Incomplete tasks | Not marked completed | Task status ≠ COMPLETED in checkpoint |

**If a new session cannot be launched for testing, record the test as NOT TESTED. Do not simulate successful session recovery.**

## Safeguards Applied (Phase 9)
- **Safeguard 1:** AGENTS.md bootstrap validation
- **Safeguard 2:** Authoritative state synchronization
- **Safeguard 3:** Interrupted task recovery