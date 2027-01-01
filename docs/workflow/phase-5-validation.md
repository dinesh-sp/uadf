# Phase 5: Testing, Validation and Refinement

**Lead:** Gamma

## Entry
Read approved scope, relevant decisions, `AGENTS.md`, and project configuration. Confirm prerequisites and any blocking gaps.

## Activities and Checkpoints

| ID | Activity | Responsible | Checkpoint | Evidence |
|---|---|---|---|---|
| 5.1 | Run unit tests | Gamma | Applicable tests executed and results recorded | Test output |
| 5.2 | Run integration tests | Gamma | Relevant interactions checked | Test output |
| 5.3 | Run E2E tests when applicable | Gamma | Critical workflows checked if required | E2E evidence |
| 5.4 | Perform regression testing | Gamma | Existing affected behavior remains valid | Regression results |
| 5.5 | Check security | Gamma | Applicable security checks recorded | Security results |
| 5.6 | Check accessibility | Gamma | Applicable accessibility checks recorded | Accessibility results |
| 5.7 | Fix defects | Gamma | Authorized corrections and retests complete | Defect links |
| 5.8 | Record validation evidence | Gamma | Commands, actual outcomes, and blocked checks documented | Evidence IDs |
| 5.9 | Prepare validation report | Gamma | PASS/FAIL/BLOCKED/N/A accurate | Validation report |
| 5.10 | Verify quality gate readiness | Gamma | All quality gate criteria addressed | Quality gate checklist |
| 5.11 | Record verified checkpoint | Gamma/Beta | Checkpoint record per template | `templates/checkpoint-record-template.md` |

## Exit Gate
No unresolved blocking failures; any unavailable required test marked BLOCKED and escalated, never PASS.

## Exception Handling
Use `docs/governance/gap-resolution-protocol.md`. Route issues directly to the responsible phase; stop affected work when a material decision is pending. Record PASS/FAIL/PENDING/BLOCKED/N/A with evidence. No silent approvals.

## Outputs
Update `docs/tracking/phase-checkpoints.md`, `docs/tracking/checkpoint-evidence.md`, and related task/decision records. Never mark unperformed work complete.

## Quality Gates Integration (Phase 10)
This phase feeds directly into Phase 10 Engineering Quality Gates. Gamma must ensure:
- Actual test results are recorded (commands, environment, output)
- BLOCKED tests have documented reasons and proposed alternatives
- Security checks cover input validation, authZ, secrets, dependencies
- Accessibility checks meet project standards (WCAG 2.1 AA default)
- Regression tests cover all modified behavior
- Defect fixes are retested with evidence
- Validation report distinguishes: direct execution vs reported results

## Templates Referenced
- `templates/validation-report-template.md` — Validation report (Activity 5.9)
- `templates/checkpoint-record-template.md` — Verified checkpoints (Activity 5.11)
- `templates/implementation-report-template.md` — Input from Phase 4

Reference: `docs/governance/engineering-quality-gates.md`, `templates/validation-report-template.md`