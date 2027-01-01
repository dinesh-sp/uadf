# UADF Workflow Overview

| Phase | Purpose | Accountable Owner | Exit |
|---|---|---|---|
| 0 | Initialize project | Alpha + Beta | Approved foundation |
| 1 | Clarify requirements | Alpha + Beta | Approved testable scope |
| 2 | Analyze and design | Beta | Approved major architecture decisions |
| 3 | Plan and hand off | Beta | Ready, accepted task briefs |
| 4 | Implement | Gamma | Scoped implementation |
| 5 | Validate and refine | Gamma | Test evidence, no unresolved blockers |
| 6 | Independently review | Beta | Reviewed with blocking findings resolved |
| 7 | Accept and close | Alpha + Beta | Alpha acceptance |
| 8 | Persistent state and session recovery | Beta | Session state synchronized, ready to proceed |
| 9 | Workflow safeguards | Beta | All 12 safeguards verified |
| 10 | Engineering quality gates | Beta | All 12 quality gates PASSED with evidence |
| 11 | Documentation updates | Beta | Documentation consistent, traceable, navigable |
| 12 | Validation and final report | Beta + Alpha | Alpha acceptance, validation complete |

Phase 0 normally runs once per application. Phase 0.5 standards and Phase 2.3 architecture decisions are reused until a material trigger requires reapproval. A feature usually starts at Phase 1. Phases 8–12 are framework-level phases applied during framework updates or major project milestones.

## Failure Routes
- Requirement gap → Phase 1; architecture gap → Phase 2; unclear task → Phase 3.
- Implementation defect → Phase 4; test issue → Phase 5 and possibly Phase 4.
- Failed review → affected earlier phase, then revalidate and re-review.
- Material change → Beta recommendation + Alpha approval before execution.
- Session recovery → Phase 8; safeguard violation → Phase 9; quality gate failure → Phase 10.
- Documentation inconsistency → Phase 11; validation failure → Phase 12.

No mandatory sequential backward traversal; use direct root-cause routing. No CI/CD or automated deployment.