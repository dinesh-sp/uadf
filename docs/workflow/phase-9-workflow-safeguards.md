# Phase 9: Workflow Safeguards

**Lead:** Beta

**Phase Type:** Cross-Cutting Support Phase (applied before risky operations, task start, phase gates — not strictly after Phase 7)

## Entry
Read approved scope, relevant decisions, `AGENTS.md`, and project configuration. Confirm prerequisites and any blocking gaps.

## Activities and Checkpoints

| ID | Activity | Responsible | Checkpoint | Evidence |
|---|---|---|---|---|
| 9.1 | Validate AGENTS.md bootstrap | Beta | Entry point exists, references current | Validation log |
| 9.2 | Synchronize authoritative state | Beta | No drift between session and repo | Sync report |
| 9.3 | Verify task dependencies met | Beta | All predecessors COMPLETED with evidence | Dependency check |
| 9.4 | Confirm approval traceability | Beta | Material changes linked to approval IDs | Approval register |
| 9.5 | Validate task scope for Gamma | Beta | Task brief contains all required fields (Safeguard 7) | Task brief review |
| 9.6 | Check framework version compatibility | Beta | Current version compatible with project (Safeguard 8) | Version check |
| 9.7 | Verify repository state clean | Beta | No unauthorized changes, secrets, conflicts (Safeguard 11) | Repo status |
| 9.8 | Record acceptance evidence plan | Beta | Each criterion has test evidence mapped (Safeguard 10) | Evidence matrix |
| 9.9 | Apply concurrent session protection | Beta | File ownership tracked per ownership map, no conflicts (Safeguard 4) | `templates/ownership-map-template.md` |
| 9.10 | Document migration safety (if version change) | Beta | Migration path documented per checklist, Alpha approved (Safeguard 12) | `templates/migration-checklist-template.md` |
| 9.11 | **Execute workflow safeguards verification** (Improvement 1) | Beta | All 12 safeguards verified for current operation | `templates/workflow-test-template.md` |

## Exit Gate
All 12 safeguards verified; no safeguard violations; ready to proceed with implementation.

## Exception Handling
Use `docs/governance/gap-resolution-protocol.md`. Route issues directly to the responsible phase; stop affected work when a material decision is pending. Record PASS/FAIL/PENDING/BLOCKED/N/A with evidence. No silent approvals.

## Outputs
Update `docs/tracking/phase-checkpoints.md`, `docs/tracking/checkpoint-evidence.md`, `docs/tracking/gap-register.md`, and related task/decision records. Never mark unperformed work complete.

## The 12 Safeguards (Reference: `docs/governance/workflow-safeguards.md`)

1. **AGENTS.md Bootstrap Validation** - Verify entry point integrity
2. **Authoritative State Synchronization** - Sync session with repo
3. **Interrupted Task Recovery** - Checkpoint/resume protocol
4. **Concurrent AI Session Protection** - File ownership tracking
5. **Task Dependency Validation** - Verify predecessors complete
6. **Approval Traceability** - Material changes link to Alpha approval
7. **Small-Model Task Scope Validation** - Tasks fit Gamma capability
8. **Framework Version Compatibility** - Version validated for project
9. **Failed Implementation Recovery** - Root cause analysis before retry
10. **Acceptance Evidence Tracking** - Criteria linked to test evidence
11. **Repository State Validation** - Clean state, no unauthorized changes
12. **Workflow Versioning and Migration Safety** - Safe version upgrades

## When Safeguards Are Applied (Cross-Cutting)
- **Before each task start:** Safeguards 5, 7, 8, 10
- **Before risky operations:** Safeguards 4, 6, 11
- **At phase gates:** All applicable safeguards
- **Before framework migration:** Safeguard 12
- **On session startup:** Safeguards 1, 2, 3

## Templates Referenced
- `templates/ownership-map-template.md` — File ownership tracking (Safeguard 4)
- `templates/migration-checklist-template.md` — Framework migration (Safeguard 12)
- `templates/checkpoint-record-template.md` — Verified checkpoints (Safeguard 3)
- `templates/session-handoff-template.md` — Session handoff (Safeguard 3)
- `templates/project-registry-template.md` — Project registry (Safeguard 4)
- `templates/workflow-test-template.md` — End-to-end workflow test (Improvement 1)

## Rules (Non-Negotiable)
- Never assume undocumented approvals.
- Never automatically repeat interrupted work.
- Never overwrite unrelated changes.
- Never start tasks with unmet dependencies.
- Never allow conflicting task ownership.
- Never mark unverified work as completed.
- Never silently change approved architecture.
- Never push directly to main.