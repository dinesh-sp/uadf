# Phase 4: Development and Implementation

**Lead:** Gamma

## Entry
Read approved scope, relevant decisions, `AGENTS.md`, and project configuration. Confirm prerequisites and any blocking gaps. Phase 9 safeguards must be satisfied.

**Prerequisite:** Phase 3 Documentation Synchronization Checkpoint (Activity 3.9) must be complete with evidence recorded.

## Activities and Checkpoints

| ID | Activity | Responsible | Checkpoint | Evidence |
|---|---|---|---|---|
| 4.1 | Follow approved task briefs | Gamma | All changes within authorized scope | Diff / task mapping |
| 4.2 | Apply TDD where appropriate | Gamma | Relevant red-green-refactor evidence | Test log |
| 4.3 | Implement functionality | Gamma | Acceptance criteria addressed | Code changes |
| 4.4 | Write relevant tests | Gamma | Success and failure cases covered | Test files |
| 4.5 | Follow coding standards | Gamma | Project conventions respected | Self-review |
| 4.6 | Follow security standards | Gamma | Relevant protections and secrets handling checked | Security notes |
| 4.7 | Update documentation | Gamma | Affected docs current | Updated docs |
| 4.8 | Perform self-review | Gamma | No obvious defects or unrelated changes | Implementation report |
| 4.9 | Apply backend engineering standards | Gamma | Backend patterns, frameworks per approved standards | Backend compliance |
| 4.10 | Apply frontend engineering standards | Gamma | Frontend patterns, frameworks per approved standards | Frontend compliance |
| 4.11 | Apply code quality principles | Gamma | SOLID, DRY, KISS, SoC, YAGNI followed | Code quality review |
| 4.12 | Record verified checkpoint | Gamma/Beta | Checkpoint record per template | `templates/checkpoint-record-template.md` |

## Exit Gate
Implementation ready for validation; no unauthorized changes or commits.

## Exception Handling
Use `docs/governance/gap-resolution-protocol.md`. Route issues directly to the responsible phase; stop affected work when a material decision is pending. Record PASS/FAIL/PENDING/BLOCKED/N/A with evidence. No silent approvals.

## Outputs
Update `docs/tracking/phase-checkpoints.md`, `docs/tracking/checkpoint-evidence.md`, and related task/decision records. Never mark unperformed work complete.

## Engineering Standards References
- **Backend:** `docs/standards/backend-engineering-standards.md` (Phase 4)
- **Frontend:** `docs/standards/frontend-engineering-standards.md` (Phase 5)
- **Code Quality:** `docs/standards/development-standards.md` (Phase 6)
- **Architecture:** `docs/standards/architecture-standards.md` (Phase 3)
- **Testing:** `docs/standards/testing-standards.md`
- **Security:** `docs/standards/security-standards.md`
- **Documentation:** `docs/standards/documentation-standards.md`

## Templates Referenced
- `templates/implementation-prompt-template.md` — Implementation instructions from Beta
- `templates/implementation-report-template.md` — Self-review output (Activity 4.8)
- `templates/checkpoint-record-template.md` — Verified checkpoints (Activity 4.12)
- `templates/validation-report-template.md` — Phase 5 output

## Code Quality Requirements (Phase 6)
All generated or modified code must be:
- Readable, Understandable, Maintainable, Testable, Secure, Consistent, Appropriately extensible
- Follow SOLID, DRY, KISS, Separation of Concerns, YAGNI
- Meaningful naming, focused functions/classes, consistent formatting
- Appropriate abstractions, minimal unnecessary dependencies
- Clear business logic, appropriate error handling
- No unexplained magic values, no unnecessary duplication, no unrelated refactoring

### Comments
Require meaningful comments for:
- Complex business rules
- Non-obvious algorithms
- Architectural decisions
- Important assumptions
- Workarounds
- Security-sensitive logic

Comments should explain WHY rather than merely WHAT. Avoid unnecessary comments on obvious code. Keep comments synchronized with implementation.