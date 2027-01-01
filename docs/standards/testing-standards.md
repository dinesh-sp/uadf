# Testing Standards

Select tools per project. For each task, Beta defines applicable unit, integration, contract, E2E, regression, accessibility, security, and performance checks.

- Gamma writes focused tests; use TDD where it adds value.
- Run relevant tests and record exact command, environment, result, and evidence.
- For TDD, confirm the initial failure was for the intended reason.
- A required test not run is **BLOCKED**, never PASS. Explain why and proposed alternative; material acceptance of unverified risk needs Alpha approval.
- After fixes, rerun affected and regression tests.
- Beta distinguishes direct verification, evidence-based review, not verified, and failed.
- Test coverage should follow risk and acceptance criteria, not an arbitrary universal percentage.

## Test-Driven Development (TDD) Guidance (Improvement 5)

TDD should be the preferred approach where it provides practical value.

### STRONGLY RECOMMENDED
- Business logic
- Complex algorithms
- Bug fixes with reproducible behavior
- Critical calculations
- High-risk behavior changes

### CONDITIONAL
- Backend API development
- React component behavior
- Integration workflows

### GENERALLY NOT REQUIRED
- UI styling
- Documentation changes
- Simple configuration changes
- Exploratory prototypes

### TDD Cycle (When Applied)
**RED:** Write a failing test that defines the expected behavior.  
**GREEN:** Implement the minimum code needed to pass the test.  
**REFACTOR:** Improve implementation while keeping tests passing.

### Exceptions
TDD is not mandatory for every task. If TDD is unsuitable, Gamma should document the reason in the task brief and apply appropriate alternative testing. Beta must verify adequate testing and implementation correctness regardless of approach.

Do not require unnecessary tests.

## Quality Gate Integration (Phase 10)

### Test Evidence Requirements
Every test execution must record:
- Exact command or method
- Environment (OS, runtime, dependencies)
- Actual result (output, exit code, artifacts)
- Status: PASS, FAIL, BLOCKED, N/A (with reason)
- Evidence link (file, log, screenshot)

### Test Categories
| Category | When Required | Tools (Examples) |
|---|---|---|
| Unit | All business logic | xUnit, Vitest, pytest, Jest |
| Integration | Component boundaries, DB, external APIs | TestContainers, WireMock, MSW |
| Contract | API consumers/providers | Pact, Schemathesis |
| E2E | Critical user journeys | Playwright, Cypress, Selenium |
| Regression | Any behavior modification | Same as original test type |
| Security | AuthZ, input validation, secrets | OWASP ZAP, custom, SAST |
| Accessibility | User-facing features | axe-core, Lighthouse |
| Performance | Latency, throughput targets | k6, JMeter, custom |

### BLOCKED Test Protocol
When a required test cannot run:
1. Document the reason (environment, data, dependency, tooling)
2. Propose alternative verification method
3. Assess risk of unverified behavior
4. Escalate to Beta for Alpha approval if material risk
5. Record in `docs/tracking/checkpoint-evidence.md` with status BLOCKED

Never mark BLOCKED as PASS. Never claim PASS without executed evidence.