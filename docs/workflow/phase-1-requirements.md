# Phase 1: Requirement Clarification

**Lead:** Alpha + Beta

## Entry
Read approved scope, relevant decisions, `AGENTS.md`, and project configuration. Confirm prerequisites and any blocking gaps.

## Activities and Checkpoints

| ID | Activity | Responsible | Checkpoint | Evidence |
|---|---|---|---|---|
| 1.1 | Gather functional requirements | Alpha + Beta | Features and outcomes documented | Requirement IDs |
| 1.2 | Gather non-functional requirements | Beta; Alpha confirms | Relevant quality expectations testable | Quality criteria |
| 1.3 | Define user journeys | Beta; Alpha confirms | Main workflows and roles covered | Journey descriptions |
| 1.4 | Identify edge cases | Beta | Invalid, boundary, and failure cases considered | Edge-case list |
| 1.5 | Establish acceptance criteria | Beta; Alpha approves | Each requirement has verifiable criteria | Acceptance criteria |
| 1.6 | Resolve ambiguities | Beta + Alpha | Blocking questions answered; assumptions recorded | Decision references |
| 1.7 | Obtain requirement approval | Alpha | Scope and criteria explicitly approved | Approval ID |

## Exit Gate
No blocking ambiguity; Alpha approves requirements and acceptance criteria.

## Exception Handling
Use `docs/governance/gap-resolution-protocol.md`. Route issues directly to the responsible phase; stop affected work when a material decision is pending. Record PASS/FAIL/PENDING/BLOCKED/N/A with evidence. No silent approvals.

## Outputs
Update `docs/tracking/phase-checkpoints.md`, `docs/tracking/checkpoint-evidence.md`, and related task/decision records. Never mark unperformed work complete.

## Requirement and Task Decomposition (Phase 7 Preview)
When requirements are approved, Beta will:
1. Analyze the requirement.
2. Identify gaps and ambiguities.
3. Inspect relevant existing code.
4. Perform impact analysis.
5. Recommend technical solutions.
6. Obtain required Alpha approval.
7. Break approved work into small, self-contained Gamma-compatible tasks.
8. Define task dependencies.
9. Define acceptance criteria.
10. Persist task instructions in Markdown.
11. Assign tasks to Gamma.
12. Review implementation reports.
13. Verify completion evidence.
14. Update persistent task status.

Each Gamma task must contain: unique task ID, parent requirement ID, objective, approved scope, relevant context, files to inspect, implementation instructions, dependencies, acceptance criteria, testing expectations, restrictions, status, assigned owner, completion evidence. Tasks must be small enough for less capable AI models to execute reliably. Do not depend on previous chat history.