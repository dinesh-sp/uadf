# Gap Register

| Gap ID | Detected in phase | Evidence / problem | Impact / severity | Owner | Routed phase | Alpha approval ID if needed | Resolution / retest evidence | Status |
|---|---|---|---|---|---|---|---|---|
| TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | OPEN |

Use OPEN, BLOCKED, IN-PROGRESS, RESOLVED, or CLOSED. Do not close without evidence; escalate repeated failed attempts.

## Safeguard Violation Tracking (Phase 9)
Track safeguard violations as gaps with specific routing:

| Safeguard | Violation Type | Typical Route |
|---|---|---|
| 1. AGENTS.md Bootstrap | Missing/corrupted entry point | Phase 8 |
| 2. State Sync | Drift between session and repo | Phase 8 |
| 3. Interrupted Recovery | Lost checkpoint, cannot resume | Phase 8 |
| 4. Concurrent Sessions | File ownership conflict | Phase 9 |
| 5. Task Dependencies | Started with unmet prerequisites | Phase 3 |
| 6. Approval Traceability | Material change without approval ID | Phase 1/2/7 |
| 7. Task Scope | Task too large for Gamma | Phase 3 |
| 8. Version Compatibility | Framework upgrade breaks project | Phase 0/12 |
| 9. Failed Recovery | Repeated implementation failures | Phase 4/6 |
| 10. Acceptance Evidence | Criteria without test evidence | Phase 5/6 |
| 11. Repository State | Unauthorized commits, secrets | Phase 9 |
| 12. Migration Safety | Version change breaks in-flight work | Phase 12 |

## Quality Gate Failure Tracking (Phase 10)
Track quality gate failures as gaps:

| Quality Gate | Failure Type | Typical Route |
|---|---|---|
| 1. Requirements | Unmapped requirement, missing criteria | Phase 1/3 |
| 2. Architecture | Deviation from approved design | Phase 2/4 |
| 3. Standards | Code violates coding standards | Phase 4 |
| 4. Tests | Missing test coverage | Phase 3/4 |
| 5. Test Results | Unexecuted or BLOCKED tests | Phase 5 |
| 6. Security | AuthZ gap, secret exposure, vuln | Phase 4/5 |
| 7. Error Handling | Missing/unclear error handling | Phase 4 |
| 8. Documentation | Stale/missing docs | Phase 11 |
| 9. Compatibility | Breaking change without migration | Phase 2/4 |
| 10. Deployment | No rollback plan, high risk | Phase 7 |
| 11. Dependencies | Predecessor incomplete | Phase 3 |
| 12. Scope | Unauthorized changes in diff | Phase 4/6 |