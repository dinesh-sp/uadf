# Engineering Quality Gates (Phase 10)

Beta must validate all of the following before considering work complete. IMPLEMENTED does not mean COMPLETED.

## Quality Gate Checklist

### 1. Requirements Satisfaction
- [ ] All approved requirements mapped to implementation
- [ ] Acceptance criteria verified with evidence
- [ ] No unauthorized scope additions
- [ ] Traceability matrix complete (`docs/tracking/requirements-traceability.md`)

### 2. Architecture Consistency
- [ ] Implementation follows approved architecture (Phase 2.3 decision)
- [ ] Component boundaries respected
- [ ] Data ownership clear
- [ ] Interfaces match specifications
- [ ] Failure behavior implemented as designed

### 3. Engineering Standards Compliance
- [ ] Code follows project coding standards (Phase 0.5)
- [ ] SOLID, DRY, KISS, Separation of Concerns, YAGNI applied
- [ ] Meaningful naming, focused functions/classes
- [ ] Consistent formatting (linted)
- [ ] Appropriate abstractions (no over-engineering)
- [ ] Minimal unnecessary dependencies
- [ ] Clear business logic separation
- [ ] Appropriate error handling
- [ ] No unexplained magic values
- [ ] No unnecessary duplication
- [ ] No unrelated refactoring

### 4. Test Implementation
- [ ] Unit tests for business logic
- [ ] Integration tests for component boundaries
- [ ] Contract tests for APIs (if applicable)
- [ ] E2E tests for critical user journeys (if applicable)
- [ ] Regression tests for modified behavior
- [ ] Security tests (if applicable)
- [ ] Accessibility tests (if applicable)
- [ ] Performance tests (if applicable)
- [ ] TDD evidence where applied (red→green→refactor)

### 5. Test Results Reviewed
- [ ] Actual test output recorded (not just "passed")
- [ ] Commands, environment, results documented
- [ ] BLOCKED tests explained with reason and alternative
- [ ] No unverified claims of passing tests
- [ ] Beta distinguishes: direct verification vs evidence-based vs not verified vs failed

### 6. Security Concerns Addressed
- [ ] Input validation on all untrusted data
- [ ] Authorization enforced on protected operations
- [ ] Secrets/credentials protected (never logged/committed)
- [ ] Secure dependency handling
- [ ] Least-privilege access
- [ ] Authentication, data retention, privacy considered
- [ ] Error disclosure minimized
- [ ] Misuse cases considered
- [ ] Material security changes escalated to Alpha

### 7. Error Handling Appropriate
- [ ] Expected errors handled gracefully
- [ ] Unexpected errors logged with context
- [ ] User-facing errors informative but not revealing
- [ ] Retry/timeout policies applied
- [ ] Idempotency where required
- [ ] Circuit breakers / fallbacks where appropriate

### 8. Documentation Updated
- [ ] Architecture decisions recorded (`docs/decisions/architecture-decisions.md`)
- [ ] API contracts updated (OpenAPI, etc.)
- [ ] README / user docs current
- [ ] Code comments for complex rules, algorithms, decisions
- [ ] Task briefs reflect actual implementation
- [ ] `docs/tracking/phase-checkpoints.md` updated

### 9. Backward Compatibility Considered
- [ ] Database migrations safe and reversible
- [ ] API changes versioned or additive
- [ ] Consumer impact assessed
- [ ] Migration/recovery plan documented
- [ ] Breaking changes approved by Alpha

### 10. Deployment and Rollback Risks Evaluated
- [ ] Deployment steps documented
- [ ] Rollback procedure defined and tested
- [ ] Data migration risks assessed
- [ ] Feature flags for risky changes
- [ ] Canary/blue-green strategy considered
- [ ] Monitoring/alerting for deployment

### 11. Task Dependencies Satisfied
- [ ] All predecessor tasks COMPLETED with evidence
- [ ] No circular dependencies
- [ ] Integration points verified

### 12. No Unauthorized Scope Changes
- [ ] Implementation matches approved task brief exactly
- [ ] Diff reviewed against brief scope
- [ ] Any deviations documented and approved

## Task Lifecycle (Documented)

| Status | Meaning | Required Evidence |
|---|---|---|
| PLANNED | Task brief created, not yet assigned | Brief document |
| ASSIGNED | Gamma accepted, prerequisites met | Acknowledgment |
| IN_PROGRESS | Implementation started | Git branch, interim commits (if authorized) |
| IMPLEMENTED | Code complete, self-review done | Implementation report, diff |
| VALIDATING | Tests running, evidence gathering | Validation report, test output |
| IN_REVIEW | Beta reviewing | Review report |
| CORRECTION_NEEDED | Blocking findings returned | Correction brief |
| ACCEPTED | Alpha approved | Acceptance record |
| COMPLETED | Closed, all evidence archived | Closure summary |
| BLOCKED | Waiting on external dependency | Gap register entry |
| CANCELLED | Explicitly cancelled | Cancellation record |

Transitions must follow the documented flow. Skip only with Alpha approval.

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