# Phase 3: Task Planning and Handoff

**Lead:** Beta

## Entry
Read approved scope, relevant decisions, `AGENTS.md`, and project configuration. Confirm prerequisites and any blocking gaps.

## Activities and Checkpoints

| ID | Activity | Responsible | Checkpoint | Evidence |
|---|---|---|---|---|
| 3.1 | Break requirements into tasks | Beta | Every approved requirement mapped | Task list |
| 3.2 | Identify dependencies | Beta | Order and prerequisites clear | Dependency list |
| 3.3 | Define task boundaries | Beta | In-scope, excluded, and owned files defined | Task brief |
| 3.4 | Establish testing expectations | Beta | Tests and evidence defined per task | Test plan |
| 3.5 | Decide on multiple AI agents | Beta | Parallelism justified and file conflicts prevented | `templates/ownership-map-template.md` |
| 3.6 | Prepare numbered Markdown task briefs | Beta | ID (CR-NNN-TASK-NNN), objective, scope, criteria, dependencies, tests complete | TASK-nnn file |
| 3.7 | Generate implementation prompts | Beta | Prompt references approved brief and boundaries per template | `templates/implementation-prompt-template.md` |
| 3.8 | Gamma task acceptance | Gamma | Prerequisites accessible; unclear instructions escalated before coding | Acknowledgment |
| 3.9 | **Synchronize documentation with approved decisions** | Beta | All applicable project documentation synchronized with approved requirements, architecture, and decisions | Documentation sync report |

## Exit Gate
Definition of Ready met; Gamma accepts a clear authorized task.

## Documentation Synchronization Checkpoint (Mandatory)
Before Gamma begins Phase 4, Beta must ensure all applicable project documentation is synchronized with approved requirements and technical decisions.

### Required Documentation Review
| # | Document | Status | Evidence / Justification |
|---|---|---|---|
| 1 | Project README | Updated / N/A |  |
| 2 | Architecture documentation | Updated / N/A |  |
| 3 | Technology stack | Updated / N/A |  |
| 4 | Project configuration (`PROJECT-CONFIG.md`) | Updated / N/A |  |
| 5 | Requirements and acceptance criteria | Synchronized / N/A |  |
| 6 | Architecture Decision Records | Recorded / N/A |  |
| 7 | API contracts | Updated / N/A |  |
| 8 | Database design | Updated / N/A |  |
| 9 | Task index and dependencies | Updated / N/A |  |
| 10 | Session handoff and current state | Current / N/A |  |

Mark non-applicable documents as **N/A** with a short justification.
Use existing project-specific filenames and paths. Do not create unnecessary duplicate documents.

### Documentation Rules (Per Phase 11 / `docs/standards/documentation-standards.md`)
- Document only approved decisions
- Distinguish planned from implemented behavior
- Preserve existing documentation conventions
- Keep references consistent
- Avoid unnecessary duplication
- Use progressive context loading
- Update documentation when decisions change
- Never invent unverified implementation details

### Exit Gate — Documentation Checkpoint
Phase 3 cannot be marked complete until:
1. ✅ Applicable documentation is updated
2. ✅ Approved architecture is recorded
3. ✅ Requirements and acceptance criteria are synchronized
4. ✅ Task briefs reference current documentation
5. ✅ Dependencies and restrictions are documented
6. ✅ Pending Alpha approvals are resolved or explicitly block affected tasks
7. ✅ Documentation references are valid
8. ✅ The Phase 3 checkpoint records evidence

Mark non-applicable documents as N/A with a short justification.

## Documentation Ownership

### Beta (Accountable)
- Accountable for documentation accuracy
- Updates planning and architecture documentation
- Ensures task briefs reference current documentation
- Validates documentation readiness

### Gamma (Follows)
- Follows approved documentation
- Reports inconsistencies
- Updates implementation-related documentation when assigned
- Does not independently change approved architecture

### Alpha (Approves)
- Approves material architectural, technical, and scope changes

## Exception Handling
Use `docs/governance/gap-resolution-protocol.md`. Route issues directly to the responsible phase; stop affected work when a material decision is pending. Record PASS/FAIL/PENDING/BLOCKED/N/A with evidence. No silent approvals.

## Outputs
Update `docs/tracking/phase-checkpoints.md`, `docs/tracking/checkpoint-evidence.md`, and related task/decision records. Never mark unperformed work complete.

## Small-Model Gamma Validation (Improvement 3)

**Purpose:** Ensure Gamma tasks are suitable for smaller AI models with limited context windows.

### Beta Responsibilities for Gamma Task Design
When breaking work into tasks, Beta must:

1. **Break complex work into small tasks** — Each task independently implementable
2. **Give each task one clear objective** — Single, focused goal
3. **Define measurable acceptance criteria** — Verifiable, testable, unambiguous
4. **Include relevant architecture constraints** — Only what Gamma needs for this task
5. **Identify necessary files and dependencies** — Explicit list, no guessing
6. **Avoid unnecessary project history** — No extraneous context
7. **Provide explicit implementation instructions** — Step-by-step where needed
8. **Define expected test evidence** — What tests, what commands, what output
9. **Define completion and blocker reporting** — How Gamma signals done/blocked
10. **Prevent unauthorized scope expansion** — Clear "Do not" boundaries

### Validation (When Gamma Execution Available)
Assign a small, low-risk task to Gamma. Evaluate:

| Criterion | Assessment |
|---|---|
| Instruction clarity | Gamma understands without clarification |
| Context sufficiency | All needed info in brief; no external lookups |
| Task completion | Gamma delivers working implementation |
| Code quality | Follows standards; passes lint/type checks |
| Testing evidence | Actual test output recorded |
| Scope compliance | No unauthorized changes |
| Clarification requests | Minimal (0–1 expected) |
| Unexpected decisions | None (architecture followed) |
| Token usage | Measured if tooling available |

**If Gamma execution is unavailable, mark the scenario NOT TESTED. Do not invent token measurements.**

## Requirement and Task Decomposition (Phase 7 - Detailed)
When Alpha provides: Change Request, User Story, Bug, or Feature Request, Beta must:

1. **Analyze the requirement** - Understand the problem, context, and desired outcome.
2. **Identify gaps and ambiguities** - Find missing information, conflicts, or unclear aspects.
3. **Inspect relevant existing code** - Review current implementation related to the requirement.
4. **Perform impact analysis** - Assess effects on architecture, data, APIs, tests, documentation, and prior approvals.
5. **Recommend technical solutions** - Present 2–3 options with trade-offs, risks, and a recommendation.
6. **Obtain required Alpha approval** - Present options and exact decision needed; record approval ID.
7. **Break approved work into small, self-contained Gamma-compatible tasks** - Each task independently implementable.
8. **Define task dependencies** - Explicit prerequisite ordering, no circular dependencies.
9. **Define acceptance criteria** - Verifiable, testable criteria per task.
10. **Persist task instructions in Markdown** - Use `templates/task-brief-template.md`.
11. **Assign tasks to Gamma** - Match task to implementer, confirm capacity.
12. **Review implementation reports** - Verify evidence matches criteria.
13. **Verify completion evidence** - Confirm tests passed, docs updated, no unauthorized changes.
14. **Update persistent task status** - Track in `docs/tracking/phase-checkpoints.md`.

Each Gamma task must contain:
- Unique task ID
- Parent requirement ID
- Objective
- Approved scope
- Relevant context
- Files to inspect
- Implementation instructions
- Dependencies
- Acceptance criteria
- Testing expectations
- Restrictions
- Status
- Assigned owner
- Completion evidence

Tasks must be small enough for less capable AI models to execute reliably. Do not depend on previous chat history.

## Templates Referenced
- `templates/task-brief-template.md` — Task brief (Activity 3.6)
- `templates/implementation-prompt-template.md` — Implementation prompt (Activity 3.7)
- `templates/ownership-map-template.md` — File ownership for parallel agents (Activity 3.5)
- `templates/bug-report-template.md` — Bug decomposition (when requirement is Bug)
- `templates/checkpoint-record-template.md` — Verified checkpoints for recovery

## Bug Handling (When Alpha Provides Bug)
When Alpha provides a Bug (per AGENTS.md Phase 7), Beta:
1. Creates `templates/bug-report-template.md` (BUG-___)
2. Logs in gap-register.md (GAP-___) with root cause analysis
3. Performs Phase 7 decomposition (14 steps) on the bug
4. If material fix needed: prepares approval request → Alpha decides
5. Creates task briefs for fix implementation

Reference: `docs/governance/engineering-quality-gates.md` (Task Lifecycle), `templates/task-brief-template.md`, `docs/governance/gap-resolution-protocol.md`