# Phase 5: Testing, Validation and Refinement

**Lead:** Gamma

## Entry
Read approved scope, relevant decisions, `AGENTS.md`, and project configuration. Confirm prerequisites and any blocking gaps.

## Activities and checkpoints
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

## Exit gate
No unresolved blocking failures; any unavailable required test marked BLOCKED and escalated, never PASS.

## Exception handling
Use `docs/governance/gap-resolution-protocol.md`. Route issues directly to the responsible phase; stop affected work when a material decision is pending. Record PASS/FAIL/PENDING/BLOCKED/N/A with evidence. No silent approvals.

## Outputs
Update `docs/tracking/phase-checkpoints.md`, `docs/tracking/checkpoint-evidence.md`, and related task/decision records. Never mark unperformed work complete.
