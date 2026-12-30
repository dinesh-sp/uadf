# Phase 6: Independent Review and Quality Assurance

**Lead:** Beta

## Entry
Read approved scope, relevant decisions, `AGENTS.md`, and project configuration. Confirm prerequisites and any blocking gaps.

## Activities and checkpoints
| ID | Activity | Responsible | Checkpoint | Evidence |
|---|---|---|---|---|
| 6.1 | Review implementation | Beta | Changes compared to approved scope | Diff review |
| 6.2 | Verify acceptance criteria | Beta | Each criterion has supporting evidence | Criteria matrix |
| 6.3 | Review architecture compliance | Beta | Approved boundaries respected | Architecture review |
| 6.4 | Review test evidence | Beta | Directly verified vs evidence-supported vs unverified vs failed distinguished | Review evidence |
| 6.5 | Identify missing functionality | Beta | Missing cases and scope deviations listed | Findings |
| 6.6 | Return defects for correction | Beta | Each finding has correction and verification criteria | Correction brief |
| 6.7 | Verify corrections | Beta | Fixes retested and reviewed | Updated review |

## Exit gate
No blocking findings; unverified claims disclosed; review decision recorded.

## Exception handling
Use `docs/governance/gap-resolution-protocol.md`. Route issues directly to the responsible phase; stop affected work when a material decision is pending. Record PASS/FAIL/PENDING/BLOCKED/N/A with evidence. No silent approvals.

## Outputs
Update `docs/tracking/phase-checkpoints.md`, `docs/tracking/checkpoint-evidence.md`, and related task/decision records. Never mark unperformed work complete.
