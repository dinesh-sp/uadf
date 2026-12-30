# Testing Standards

Select tools per project. For each task, Beta defines applicable unit, integration, contract, E2E, regression, accessibility, security, and performance checks.

- Gamma writes focused tests; use TDD where it adds value.
- Run relevant tests and record exact command, environment, result, and evidence.
- For TDD, confirm the initial failure was for the intended reason.
- A required test not run is **BLOCKED**, never PASS. Explain why and proposed alternative; material acceptance of unverified risk needs Alpha approval.
- After fixes, rerun affected and regression tests.
- Beta distinguishes direct verification, evidence-based review, not verified, and failed.
- Test coverage should follow risk and acceptance criteria, not an arbitrary universal percentage.
