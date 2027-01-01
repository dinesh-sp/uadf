# Phase 7: Final Review and Closure

**Lead:** Beta + Alpha

## Entry
Read approved scope, relevant decisions, `AGENTS.md`, and project configuration. Confirm prerequisites and any blocking gaps. Phase 6 review must be PASSED.

## Activities and Checkpoints

| ID | Activity | Responsible | Checkpoint | Evidence |
|---|---|---|---|---|
| 7.1 | Confirm required tests passed | Beta | Mandatory tests have evidence or approved exception | Validation summary |
| 7.2 | Confirm review findings resolved | Beta | No open blocking review findings | Review report |
| 7.3 | Verify documentation | Beta | Affected records consistent | Doc review |
| 7.4 | Record known limitations | Beta | Exceptions and limitations disclosed | Limitations list |
| 7.5 | Prepare final summary | Beta | Scope, evidence, risks, status accurate | Closure summary |
| 7.6 | Obtain Alpha acceptance | Alpha | Explicit acceptance or rejection recorded | Approval ID |
| 7.7 | Close the task | Beta | Only accepted work moved to completed | Task status |
| 7.8 | Record final checkpoint | Beta | Final checkpoint record per template | `templates/checkpoint-record-template.md` |

## Exit Gate
Accepted → completed; returned → correction loop; cancelled/deferred → documented, never marked completed.

## Exception Handling
Use `docs/governance/gap-resolution-protocol.md`. Route issues directly to the responsible phase; stop affected work when a material decision is pending. Record PASS/FAIL/PENDING/BLOCKED/N/A with evidence. No silent approvals.

## Outputs
Update `docs/tracking/phase-checkpoints.md`, `docs/tracking/checkpoint-evidence.md`, and related task/decision records. Never mark unperformed work complete.

## Integration with Phase 12 (Framework Validation)
For framework-level updates or major milestones, Phase 7 closure triggers Phase 12 Validation and Final Report:

1. Validate Markdown structure
2. Validate internal file references
3. Check role consistency
4. Check approval boundaries
5. Check task lifecycle consistency
6. Check session recovery behavior
7. Check Git safety rules
8. Identify remaining gaps
9. Provide list of changed files with reasons
10. Prepare final report with mandatory elements

## Templates Referenced
- `templates/checkpoint-record-template.md` — Final checkpoint (Activity 7.8)
- `templates/review-report-template.md` — Input from Phase 6
- `templates/validation-report-template.md` — Input from Phase 5

Reference: `docs/workflow/phase-12-validation.md`

## Final Acceptance
Alpha provides explicit acceptance. Record in `docs/decisions/human-approvals.md` with:
- Approval ID
- Date/reference
- Related requirement/task/change
- Decision requested
- Alpha decision
- Conditions
- Affected docs

Only accepted work moves to COMPLETED status. Returned work loops to Phase 4. Cancelled/deferred work is documented with reason, never marked COMPLETED.