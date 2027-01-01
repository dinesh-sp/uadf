# Phase 12: Validation and Final Report

**Lead:** Beta + Alpha

**Phase Type:** Cross-Cutting Support Phase (applied at phase gates, milestone closure, framework updates — not strictly after Phase 7)

## Entry
Read approved scope, relevant decisions, `AGENTS.md`, and project configuration. Confirm prerequisites and any blocking gaps. Documentation updates (Phase 11) must be complete.

## Activities and Checkpoints

| ID | Activity | Responsible | Checkpoint | Evidence |
|---|---|---|---|---|
| 12.1 | Validate Markdown structure | Beta | All .md files parse, headings consistent | Lint/structure report |
| 12.2 | Validate internal file references | Beta | All relative links resolve | Link validation |
| 12.3 | Check role consistency | Beta | Alpha/Beta/Gamma used correctly throughout | Role audit |
| 12.4 | Check approval boundaries | Beta | Material changes require Alpha approval | Approval audit |
| 12.5 | Check task lifecycle consistency | Beta | Status transitions follow defined flow | Lifecycle audit |
| 12.6 | Check session recovery behavior | Beta | Phase 8 procedures documented and tested | Recovery test |
| 12.7 | Check Git safety rules | Beta | Git governance enforced, no violations | Git audit |
| 12.8 | Identify remaining gaps | Beta | Gap register reviewed, all resolved or escalated | Gap register |
| 12.9 | **Check Phase 3 Documentation Sync Checkpoint** | Beta | Phase 3.9 evidence recorded; docs synchronized pre-Phase 4 | Checkpoint record |
| 12.10 | Compile changed files list | Beta | Complete list with reasons | Change log |
| 12.11 | Prepare final validation report | Beta | All validation items addressed | Validation report |
| 12.12 | Obtain Alpha acceptance | Alpha | Explicit acceptance or rejection | Acceptance record |
| 12.13 | Close task/framework update | Beta | Only accepted work completed | Closure record |

## Exit Gate
Alpha accepts the framework update; all validation checks PASSED or BLOCKED with authorized exceptions; final report delivered.

## Exception Handling
Use `docs/governance/gap-resolution-protocol.md`. Route issues directly to the responsible phase; stop affected work when a material decision is pending. Record PASS/FAIL/PENDING/BLOCKED/N/A with evidence. No silent approvals.

## Outputs
Update `docs/tracking/phase-checkpoints.md`, `docs/tracking/checkpoint-evidence.md`, `docs/decisions/change-log.md`, `docs/decisions/human-approvals.md`, and `VERSION.md`. Never mark unperformed work complete.

## Templates Referenced
- `templates/checkpoint-record-template.md` — Final checkpoint verification
- `templates/migration-checklist-template.md` — If framework migration
- `templates/session-handoff-template.md` — Session state for next session

## Final Report Requirements (Mandatory)

The final report MUST include:

1. **Existing framework version identified** - Version before changes
2. **Files inspected** - Complete list of files read during upgrade
3. **Files modified** - Complete list with change descriptions
4. **Files created** - Complete list with purpose
5. **Requirements incorporated** - Mapping of new requirements to implementations
6. **Existing behavior preserved** - Confirmation of non-regression
7. **Conflicts resolved** - Any conflicts found and how resolved
8. **Validation performed** - All 8 validation checks (12.1-12.8) with results
9. **Remaining risks** - Known limitations, technical debt, open gaps
10. **Pending Alpha decisions** - Any items requiring future Alpha input

## Validation Checklist (Execution)

- [ ] Markdown structure valid (no syntax errors, consistent headings)
- [ ] Internal file references valid (all links resolve)
- [ ] Role consistency (Alpha/Beta/Gamma used per definitions)
- [ ] Approval boundaries clear (material changes require Alpha)
- [ ] Task lifecycle consistent (status transitions enforced)
- [ ] Session recovery behavior (Phase 8 procedures work)
- [ ] Git safety rules (governance enforced)
- [ ] **Phase 3 Documentation Sync Checkpoint verified** (Activity 3.9 complete with evidence)
- [ ] Remaining gaps identified (gap register reviewed)

Do not claim validation was performed unless it was actually executed.