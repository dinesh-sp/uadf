# Phase 6: Independent Review and Quality Assurance

**Lead:** Beta

## Entry
Read approved scope, relevant decisions, `AGENTS.md`, and project configuration. Confirm prerequisites and any blocking gaps. Phase 5 validation must be complete with evidence.

## Activities and Checkpoints

| ID | Activity | Responsible | Checkpoint | Evidence |
|---|---|---|---|---|
| 6.1 | Review implementation | Beta | Changes compared to approved scope | Diff review |
| 6.2 | Verify acceptance criteria | Beta | Each criterion has supporting evidence | Criteria matrix |
| 6.3 | Review architecture compliance | Beta | Approved boundaries respected | Architecture review |
| 6.4 | Review test evidence | Beta | Directly verified vs evidence-supported vs unverified vs failed distinguished | Review evidence |
| 6.5 | Identify missing functionality | Beta | Missing cases and scope deviations listed | Findings |
| 6.6 | Return defects for correction | Beta | Each finding has correction and verification criteria | Correction brief |
| 6.7 | Verify corrections | Beta | Fixes retested and reviewed | Updated review |
| 6.8 | Execute quality gates | Beta | All 12 quality gates validated with evidence | Quality gate report |
| 6.9 | Record verified checkpoint | Beta | Checkpoint record per template | `templates/checkpoint-record-template.md` |

## Exit Gate
No blocking findings; unverified claims disclosed; review decision recorded.

## Exception Handling
Use `docs/governance/gap-resolution-protocol.md`. Route issues directly to the responsible phase; stop affected work when a material decision is pending. Record PASS/FAIL/PENDING/BLOCKED/N/A with evidence. No silent approvals.

## Outputs
Update `docs/tracking/phase-checkpoints.md`, `docs/tracking/checkpoint-evidence.md`, and related task/decision records. Never mark unperformed work complete.

## Quality Gates Execution (Phase 10)
Beta must validate all 12 quality gates before review passes:

1. **Requirements Satisfaction** - Traceability matrix complete
2. **Architecture Consistency** - Implementation matches approved architecture
3. **Engineering Standards** - Code follows standards, principles, formatting
4. **Test Implementation** - Relevant tests exist for all criteria
5. **Test Results Reviewed** - Actual output recorded, BLOCKED explained
6. **Security Concerns** - Input validation, authZ, secrets, dependencies
7. **Error Handling** - Expected/unexpected errors handled appropriately
8. **Documentation Updated** - Affected docs current, decisions recorded
9. **Backward Compatibility** - Migrations safe, APIs versioned
10. **Deployment/Rollback Risks** - Plan documented, rollback tested
11. **Task Dependencies** - Predecessors COMPLETED with evidence
12. **No Unauthorized Scope Changes** - Diff matches approved brief

## Beta Independent Verification Procedure
Beta must directly verify implementation rather than trust Gamma's reports. For each quality gate:

### Direct Verification (when execution access available)
1. **Inspect actual code changes** — Review diff against task brief scope
2. **Review acceptance criteria** — Map each criterion to implementation evidence
3. **Review test commands and results** — Re-run critical tests; inspect actual output
4. **Independently execute relevant checks** — Run linter, type checker, security scans
5. **Distinguish verification levels** in review report:
   - **Direct:** Beta executed test/command and observed result
   - **Secondary Evidence:** Beta reviewed Gamma's recorded output (commands, logs, artifacts)
   - **Not Verified:** No evidence available; marked explicitly
   - **Failed:** Evidence shows failure

### When Execution Access Unavailable
- Mark checks as **NOT VERIFIED** with reason
- Request Gamma to provide additional evidence (logs, screenshots, artifacts)
- Escalate to Alpha if material risk unverified
- **Never claim tests passed without evidence**

### Verification Checklist per Quality Gate
| Gate | Direct Verification Method |
|---|---|
| 1. Requirements | Trace each requirement to code + test |
| 2. Architecture | Compare diff to ADR boundaries |
| 3. Standards | Run linter; spot-check principles |
| 4. Tests | Re-run test suite; check coverage |
| 5. Test Results | Inspect actual output logs |
| 6. Security | Run SAST; check secrets scan |
| 7. Error Handling | Inject faults; verify handling |
| 8. Documentation | Cross-ref docs to code changes |
| 9. Compatibility | Run migration dry-run |
| 10. Deployment | Review deploy scripts; check rollback |
| 11. Dependencies | Verify predecessor evidence |
| 12. Scope | Diff vs task brief |

## Templates Referenced
- `templates/review-report-template.md` — Review report (Activity 6.8)
- `templates/checkpoint-record-template.md` — Verified checkpoints (Activity 6.9)
- `templates/validation-report-template.md` — Input from Phase 5
- `templates/implementation-report-template.md` — Input from Phase 4

Reference: `docs/governance/engineering-quality-gates.md`, `templates/review-report-template.md`

## Review Decision
- **PASS** - All gates satisfied, no blocking findings
- **RETURN FOR CORRECTION** - Blocking findings with correction briefs
- **BLOCKED** - External dependency or missing approval

A report from Gamma is not equivalent to independent execution. Beta must directly verify or clearly mark as evidence-supported.