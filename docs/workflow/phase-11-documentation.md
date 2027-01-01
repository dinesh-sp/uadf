# Phase 11: Documentation Updates

**Lead:** Beta

**Phase Type:** Cross-Cutting Support Phase (applied after any change affecting behavior, contracts, decisions — not strictly after Phase 7)

## Entry
Read approved scope, relevant decisions, `AGENTS.md`, and project configuration. Confirm prerequisites and any blocking gaps. Quality gates (Phase 10) must be satisfied.

## Activities and Checkpoints

| ID | Activity | Responsible | Checkpoint | Evidence |
|---|---|---|---|---|
| 11.1 | Update affected Markdown files | Beta/Gamma | Only changed behavior documented | Diff of docs |
| 11.2 | Verify no conflicting rules | Beta | Cross-reference check passes | Conflict report |
| 11.3 | Verify no unnecessary duplication | Beta | Single source of truth per topic | Deduplication check |
| 11.4 | Verify no broken references | Beta | All internal links resolve | Link check |
| 11.5 | Verify clear ownership boundaries | Beta | Each file/section has clear owner | Ownership map |
| 11.6 | Verify explicit approval requirements | Beta | Material changes reference approval IDs | Approval trace |
| 11.7 | Verify consistent terminology | Beta | Glossary/terms consistent across files | Terminology check |
| 11.8 | Verify token-efficient instructions | Beta | Progressive loading supported | Context map |
| 11.9 | Verify reusable project-agnostic standards | Beta | Standards separable from project config | Standards audit |
| 11.10 | Archive superseded decisions | Beta | Superseded marked, not deleted | Archive log |

## Exit Gate
Documentation consistent, traceable, and navigable; no conflicts, duplicates, or broken links; all changes traceable to approvals.

## Exception Handling
Use `docs/governance/gap-resolution-protocol.md`. Route issues directly to the responsible phase; stop affected work when a material decision is pending. Record PASS/FAIL/PENDING/BLOCKED/N/A with evidence. No silent approvals.

## Outputs
Update `docs/tracking/phase-checkpoints.md`, `docs/tracking/checkpoint-evidence.md`, and related task/decision records. Never mark unperformed work complete.

## Documentation Update Rules (Reference: `docs/governance/framework-change-policy.md`, Phase 11)
- Update existing Markdown files where appropriate.
- Prefer existing files and directories.
- Create new files only when necessary.
- Ensure:
  - No conflicting rules.
  - No unnecessary duplication.
  - No broken Markdown references.
  - Clear ownership boundaries.
  - Explicit approval requirements.
  - Consistent terminology.
  - Token-efficient instructions.
  - Reusable project-agnostic standards.
- Preserve the existing framework structure unless restructuring is justified.

## New Templates Added (v2.6 Corrections)
- `templates/session-handoff-template.md` — Session recovery
- `templates/project-registry-template.md` — Multi-project management
- `templates/implementation-prompt-template.md` — Beta→Gamma handoff
- `templates/bug-report-template.md` — Bug decomposition
- `templates/ownership-map-template.md` — Concurrent session coordination
- `templates/checkpoint-record-template.md` — Verified checkpoints
- `templates/migration-checklist-template.md` — Framework migration
- `templates/approval-request-template.md` — Updated with urgency/escalation

## Progressive Context Loading Map
- **Always load:** `AGENTS.md`, `PROJECT-CONFIG.md`
- **Active phase:** Current phase document
- **Governance:** Only relevant policies (referenced by phase)
- **Standards:** Only applicable standards (referenced by phase/task)
- **Decisions:** Only relevant approvals/architecture decisions
- **Tasks:** Only active task brief and dependencies
- **Tracking:** Only current phase checkpoints and open gaps
- **Documentation Sync Checkpoint:** Phase 3.9 evidence (pre-Phase 4 synchronization)

Do not load every Markdown file by default.