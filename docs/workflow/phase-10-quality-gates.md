# Phase 10: Engineering Quality Gates

**Lead:** Beta

**Phase Type:** Cross-Cutting Support Phase (applied during validation (Phase 5), review (Phase 6), closure (Phase 7) — not strictly after Phase 7)

## Entry
Read approved scope, relevant decisions, `AGENTS.md`, and project configuration. Confirm prerequisites and any blocking gaps. Phase 9 safeguards must be satisfied.

## Activities and Checkpoints

| ID | Activity | Responsible | Checkpoint | Evidence |
|---|---|---|---|---|
| 10.1 | Verify requirements satisfaction | Beta | All approved requirements mapped and verified | Traceability matrix |
| 10.2 | Verify architecture consistency | Beta | Implementation matches approved architecture | Architecture review |
| 10.3 | Verify engineering standards | Beta | Code follows coding standards, principles | Lint report, code review |
| 10.4 | Verify test implementation | Beta | Relevant tests exist for all criteria | Test inventory |
| 10.5 | Review actual test results | Beta | Commands, output, evidence recorded | Test evidence |
| 10.6 | Verify security concerns addressed | Beta | Input validation, authZ, secrets, dependencies | Security checklist |
| 10.7 | Verify error handling | Beta | Expected/unexpected errors handled | Error handling review |
| 10.8 | Verify documentation updated | Beta | Affected docs current | Doc review |
| 10.9 | Assess backward compatibility | Beta | Migrations safe, APIs versioned | Compatibility report |
| 10.10 | Evaluate deployment/rollback risks | Beta | Deployment plan, rollback tested | Risk assessment |
| 10.11 | Confirm task dependencies satisfied | Beta | All predecessors COMPLETED | Dependency check |
| 10.12 | Verify no unauthorized scope changes | Beta | Diff matches approved brief | Scope verification |

## Exit Gate
All 12 quality gates PASSED with evidence; no blocking findings; Beta records review decision.

## Exception Handling
Use `docs/governance/gap-resolution-protocol.md`. Route issues directly to the responsible phase; stop affected work when a material decision is pending. Record PASS/FAIL/PENDING/BLOCKED/N/A with evidence. No silent approvals.

## Outputs
Update `docs/tracking/phase-checkpoints.md`, `docs/tracking/checkpoint-evidence.md`, and related task/decision records. Never mark unperformed work complete.

## Quality Gates Reference
Full checklist in `docs/governance/engineering-quality-gates.md`.

## Beta Independent Verification
See `docs/governance/engineering-quality-gates.md` for detailed verification procedure.

## Templates Referenced
- `templates/review-report-template.md` — Quality gate verification (Activity 10.x)
- `templates/checkpoint-record-template.md` — Verified checkpoints
- `templates/validation-report-template.md` — Input from Phase 5
- `templates/implementation-report-template.md` — Input from Phase 4

## TDD Guidance Reference
See `docs/standards/testing-standards.md` for TDD applicability (Strongly Recommended / Conditional / Not Required) and cycle (RED → GREEN → REFACTOR).

## Task Lifecycle (Enforced)
| Status | Transition Requirement |
|---|---|
| PLANNED → ASSIGNED | Gamma accepts brief, prerequisites met |
| ASSIGNED → IN_PROGRESS | Implementation started |
| IN_PROGRESS → IMPLEMENTED | Self-review complete, implementation report |
| IMPLEMENTED → VALIDATING | Tests executed, evidence recorded |
| VALIDATING → IN_REVIEW | Validation report ready |
| IN_REVIEW → CORRECTION_NEEDED | Blocking findings (loop to IN_PROGRESS) |
| IN_REVIEW → ACCEPTED | All gates PASS, Alpha accepts |
| ACCEPTED → COMPLETED | Beta closes task |
| Any → BLOCKED | External dependency, record in gap register |
| Any → CANCELLED | Explicit Alpha decision |

IMPLEMENTED does not mean COMPLETED. Only ACCEPTED work moves to COMPLETED.