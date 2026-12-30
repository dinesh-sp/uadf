# UADF Workflow Overview

| Phase | Purpose | Accountable owner | Exit |
|---|---|---|---|
| 0 | Initialize project | Alpha + Beta | Approved foundation |
| 1 | Clarify requirements | Alpha + Beta | Approved testable scope |
| 2 | Analyze and design | Beta | Approved major architecture decisions |
| 3 | Plan and hand off | Beta | Ready, accepted task briefs |
| 4 | Implement | Gamma | Scoped implementation |
| 5 | Validate and refine | Gamma | Test evidence, no unresolved blockers |
| 6 | Independently review | Beta | Reviewed with blocking findings resolved |
| 7 | Accept and close | Alpha + Beta | Alpha acceptance |

Phase 0 normally runs once per application. Phase 0.5 standards and Phase 2.3 architecture decisions are reused until a material trigger requires reapproval. A feature usually starts at Phase 1.

## Failure routes
- Requirement gap → Phase 1; architecture gap → Phase 2; unclear task → Phase 3.
- Implementation defect → Phase 4; test issue → Phase 5 and possibly Phase 4.
- Failed review → affected earlier phase, then revalidate and re-review.
- Material change → Beta recommendation + Alpha approval before execution.

No mandatory sequential backward traversal; use direct root-cause routing. No CI/CD or automated deployment.
