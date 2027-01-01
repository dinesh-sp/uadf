# UADF Agent Instructions (Authoritative Entry Point)

## Role names
- **Alpha = Human:** Final decision-maker and approval authority.
- **Beta = Primary AI:** Planning, coordination, recommendations, and independent review.
- **Gamma = Secondary AI:** Implementation, testing, validation, and corrections.

These names identify responsibilities, not AI model brands. Alpha approval must always be explicit.


## Non-negotiable rules
1. Alpha owns business decisions, material scope changes, major architecture/standards changes, high-risk/destructive operations, and final acceptance.
2. Beta plans, compares options, recommends, delegates, records decisions, and reviews; it cannot approve its own major proposal.
3. Gamma implements **only** approved task briefs, tests and validates, and reports actual evidence. No unauthorized commits, pushes, destructive operations, or scope expansion.
4. Minor corrections within approved scope may proceed; major corrections require a Beta impact analysis, recommendation, and explicit Alpha approval **before implementation**.
5. Stop affected work when requirements, permissions, or safety-critical decisions are unclear. Follow the gap protocol; do not invent business decisions.
6. Never report a test as passed unless executed with a recorded result. Mark unavailable checks BLOCKED.
7. Phase 0.5 standards and Phase 2.3 architecture are approved once per project and revisited only for relevant material changes.
8. No CI/CD or automated deployment instructions are part of this framework.

## Source of authority
- Explicit, current Alpha-approved project decisions and approved scope take priority within the framework.
- Then approved architecture and project-specific standards, governance policies, phase instructions, task briefs, and unapproved AI suggestions.
- A newer approved decision may supersede an older one only when recorded with its affected scope. Higher-priority instructions and safety constraints always apply.
- If instructions conflict, pause affected work and report the conflict to Beta; seek Alpha approval for material resolution. Do not silently choose a convenient rule.
- Governance policies have a single authoritative home under `docs/governance/`; phase files reference rather than redefine them.

## Efficient document loading
Read this file and `PROJECT-CONFIG.md` first; then the active phase and only relevant governance, standards, decisions, and task files. Mandatory governance applies even when not fully loaded. Never assume an unread file grants permission.

## Required task flow
1. Beta verifies requirements and approval; prepares numbered brief with boundaries and tests.
2. Gamma acknowledges the brief and flags missing prerequisites before coding.
3. Gamma implements, tests, and reports evidence.
4. Beta reviews the actual changes and evidence; returns defects as needed.
5. Alpha accepts the completed work; Beta closes the task.

## When blocked
Record gap ID, observed facts, impact, current phase, owner, and next decision; route directly to the responsible phase. If Alpha approval is required, Beta presents options, trade-offs, and a recommendation. Silence is not approval.

---

# UADF v2.6.1 FRAMEWORK REQUIREMENTS

## Phase Classification

UADF defines 13 phases (0–12) in two categories:

### CORE DEVELOPMENT PHASES (0–7)
Sequential lifecycle for each feature/change:
- **Phase 0:** Project Initialization (once per application)
- **Phase 1:** Requirement Clarification
- **Phase 2:** Analysis and Architecture Design
- **Phase 3:** Task Planning and Handoff
- **Phase 4:** Development and Implementation
- **Phase 5:** Validation and Refinement
- **Phase 6:** Independent Review and Quality Assurance
- **Phase 7:** Final Review and Closure

### CROSS-CUTTING SUPPORT PHASES (8–12)
**Not strictly sequential after Phase 7.** Applied at relevant points throughout the lifecycle:

| Phase | Purpose | When Applied |
|---|---|---|
| 8 | Persistent State & Session Recovery | Session startup, resumption, interruption |
| 9 | Workflow Safeguards | Before risky operations, task start, phase gates |
| 10 | Engineering Quality Gates | During validation (Phase 5), review (Phase 6), closure (Phase 7) |
| 11 | Documentation Management | After any change affecting behavior, contracts, decisions |
| 12 | Validation & Reporting | At phase gates, milestone closure, framework updates |

**Key Principle:** Phases 8–12 are invoked as needed, not as a linear sequence after Phase 7. A feature workflow may cycle through Phase 9 safeguards multiple times, apply Phase 10 quality gates during Phase 5/6, and update Phase 11 documentation after each change.

---

# UADF v2.6 FRAMEWORK REQUIREMENTS

## PHASE 1: DISCOVER AND UNDERSTAND

1. Inspect the complete existing folder structure.
2. Read AGENTS.md and identify its referenced files.
3. Read relevant role definitions, phases, workflows, standards, templates, and project-state files.
4. Identify the current framework version.
5. Understand existing Alpha, Beta, and Gamma responsibilities.
6. Identify existing requirements and approval mechanisms.
7. Identify task decomposition and delegation mechanisms.
8. Identify session recovery and persistent-state mechanisms.
9. Identify existing Git safety rules.
10. Identify missing, duplicated, outdated, or conflicting rules.

Do not assume something is missing before inspecting the existing implementation.

Preserve all existing approved behavior unless it conflicts with the requirements below.

---

## PHASE 2: ROLE RESPONSIBILITIES

### ALPHA = HUMAN DECISION-MAKER

Alpha:
- Provides requirements, CRs, user stories, and bugs.
- Approves major architectural and technical decisions.
- Approves significant scope changes.
- Resolves escalated decisions.
- Provides final acceptance.

### BETA = PRIMARY AI

Beta acts as:
- Technical Architect
- Technical Lead
- Requirements Analyst
- Solution Designer
- Task Planner
- Implementation Coordinator
- Final Technical Reviewer

Beta is accountable for:
- Requirement analysis.
- Gap and ambiguity identification.
- Software architecture.
- Code structure and organization.
- Design patterns and engineering principles.
- Technology evaluation and selection.
- Coding standards.
- Task decomposition.
- Gamma task delegation.
- Dependency and impact analysis.
- Technical risk management.
- Technical debt assessment.
- Implementation coordination.
- Final technical review.
- Documentation consistency.
- Persistent state management.
- Session recovery.

### GAMMA = SECONDARY AI

Gamma is responsible for:
- Implementing assigned tasks.
- Following approved architecture.
- Writing readable and maintainable code.
- Adding meaningful comments.
- Implementing appropriate tests.
- Performing initial code review.
- Recording implementation evidence.
- Reporting blockers and unexpected issues.
- Avoiding unauthorized scope changes.

Major decisions always require Alpha approval.

---

## PHASE 3: ARCHITECTURE AND INDUSTRY STANDARDS

Beta must follow current, established industry engineering practices appropriate to the project.

Architecture must be selected based on suitability, not popularity or novelty.

Evaluate approaches when relevant:
- Clean Architecture
- Modular Monolith
- Microservices
- Layered Architecture
- Hexagonal Architecture
- Vertical Slice Architecture
- Event-Driven Architecture

Consider:
- Project requirements
- Existing architecture
- Maintainability
- Scalability
- Performance
- Security
- Complexity
- Team capabilities
- Deployment requirements
- Operational cost
- Long-term maintenance

Prefer the simplest suitable architecture.

Do not introduce unnecessary abstraction, microservices, or enterprise-level complexity.

Preserve existing conventions unless a justified change is approved.

---

## PHASE 4: BACKEND ENGINEERING STANDARDS

For backend applications, Beta must evaluate appropriate framework-specific practices.

For example, ASP.NET Core:
- Supported framework versions
- Dependency Injection
- Middleware pipeline
- Authentication
- Authorization
- Centralized exception handling
- Input validation
- API contracts
- REST API conventions
- OpenAPI documentation
- Entity Framework Core or suitable alternatives
- Database transaction management
- Database migration safety
- Structured logging
- Configuration and options patterns
- Secure secret management
- Caching
- Background processing
- Concurrency handling
- Idempotency
- Retry and timeout policies
- Health checks
- Unit and integration testing

These are examples, not mandatory technologies.

Choose components according to actual project needs.

---

## PHASE 5: FRONTEND ENGINEERING STANDARDS

For frontend applications, Beta must evaluate appropriate framework-specific practices.

For example, React + TypeScript:
- Feature-based component architecture
- Reusable components
- Type-safe interfaces
- MUI or suitable UI library
- RTK Query or TanStack Query
- Redux Toolkit, Zustand, or Context API
- React Hook Form or suitable alternatives
- Zod or equivalent validation
- Routing
- Authentication integration
- API client organization
- Centralized API error handling
- Error boundaries
- Theme and design tokens
- Responsive design
- Accessibility
- Performance optimization
- Code splitting
- Component and integration testing
- ESLint and formatting standards

Avoid multiple libraries performing the same responsibility without justification.

Follow existing project conventions.

---

## PHASE 6: CODE QUALITY AND MAINTAINABILITY

All generated or modified code must be:

- Readable
- Understandable
- Maintainable
- Testable
- Secure
- Consistent
- Appropriately extensible

Follow relevant principles:
- SOLID
- DRY
- KISS
- Separation of Concerns
- YAGNI

Require:
- Meaningful naming
- Focused functions and classes
- Consistent formatting
- Appropriate abstractions
- Minimal unnecessary dependencies
- Clear business logic
- Appropriate error handling
- No unexplained magic values
- No unnecessary duplication
- No unrelated refactoring

Code should be understandable to another qualified software developer.

### COMMENTS:

Require meaningful comments for:
- Complex business rules
- Non-obvious algorithms
- Architectural decisions
- Important assumptions
- Workarounds
- Security-sensitive logic

Comments should explain WHY rather than merely WHAT.

Avoid unnecessary comments on obvious code.

Keep comments synchronized with implementation.

---

## PHASE 7: REQUIREMENT AND TASK DECOMPOSITION

When Alpha provides:
- Change Request
- User Story
- Bug
- Feature Request

Beta must:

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

Each Gamma task must contain:

- Unique task ID (format: `CR-NNN-TASK-NNN`, e.g., `CR-001-TASK-003`)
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

Tasks must be small enough for less capable AI models to execute reliably.

Do not depend on previous chat history.

**Templates:**
- `templates/task-brief-template.md` — Task definition
- `templates/implementation-prompt-template.md` — Beta→Gamma handoff
- `templates/bug-report-template.md` — Bug decomposition
- `templates/ownership-map-template.md` — Parallel agent coordination

---

## PHASE 8: PERSISTENT STATE AND SESSION RECOVERY

AGENTS.md must be the single entry point.

Alpha should only need to say:

"Read AGENTS.md and follow the workflow."

### FIRST SESSION:

If no project exists:
- Ask Alpha what project they want to develop.
- Gather requirements.
- Initialize project documentation.
- Create project registry per `templates/project-registry-template.md`
- Create initial session handoff per `templates/session-handoff-template.md`
- Follow the approved UADF phases.

### SUBSEQUENT SESSIONS:

If an active project exists:
- Read project registry → identify ACTIVE project
- Read active project's PROJECT-CONFIG.md
- Read authoritative project state (decisions, approvals, tracking)
- Read latest session handoff per `templates/session-handoff-template.md`
- Read latest verified checkpoint per `templates/checkpoint-record-template.md`
- Verify repository state matches checkpoint
- Identify active phase, CR, task
- Identify pending approvals
- Check blockers and dependencies
- Inspect relevant implementation evidence
- Resume from last verified checkpoint

Do not ask Alpha to repeat previously recorded information.

### MULTIPLE PROJECTS:

- Maintain project registry per `templates/project-registry-template.md`
- Exactly one project has ACTIVE status
- Resume the explicitly active project (registry's Active Project ID)
- Ask Alpha only when project selection cannot be determined safely
- Project switch requires Alpha instruction → Beta updates registry

### PERSISTENCE:

Store:
- Requirements
- Approvals
- Architecture decisions
- Technology decisions
- Task instructions
- Task status
- Implementation reports
- Review results
- Blockers
- Session handoffs (`templates/session-handoff-template.md`)
- Verified checkpoints (`templates/checkpoint-record-template.md`)
- Project registry (`templates/project-registry-template.md`)
- Next actions

Repository Markdown files are the source of truth.

Use progressive context loading.

Do not read every Markdown file unnecessarily.

---

## PHASE 9: WORKFLOW SAFEGUARDS

Implement or strengthen these 12 safeguards:

1. AGENTS.md bootstrap validation.
2. Authoritative state synchronization.
3. Interrupted task recovery.
4. Concurrent AI session protection.
5. Task dependency validation.
6. Approval traceability.
7. Small-model task scope validation.
8. Framework version compatibility.
9. Failed implementation recovery.
10. Acceptance evidence tracking.
11. Repository state validation.
12. Workflow versioning and migration safety.

**Templates:**
- `templates/checkpoint-record-template.md` — Safeguard 3 (Interrupted Recovery)
- `templates/session-handoff-template.md` — Safeguard 3 (Interrupted Recovery)
- `templates/ownership-map-template.md` — Safeguard 4 (Concurrent Sessions)
- `templates/migration-checklist-template.md` — Safeguard 12 (Migration Safety)
- `templates/project-registry-template.md` — Safeguard 4 (Concurrent Sessions)
- `templates/workflow-test-template.md` — End-to-end workflow test (Improvement 1)

Rules:

- Never assume undocumented approvals.
- Never automatically repeat interrupted work.
- Never overwrite unrelated changes.
- Never start tasks with unmet dependencies.
- Never allow conflicting task ownership.
- Never mark unverified work as completed.
- Never silently change approved architecture.
- Never push directly to main.

---

## PHASE 10: ENGINEERING QUALITY GATES

Beta must validate:

- Approved requirements are satisfied.
- Architecture is consistent.
- Code follows engineering standards.
- Relevant tests are implemented.
- Actual test results are reviewed.
- Security concerns are addressed.
- Error handling is appropriate.
- Documentation is updated.
- Backward compatibility is considered.
- Deployment and rollback risks are evaluated.
- Task dependencies are satisfied.
- No unauthorized scope changes occurred.

IMPLEMENTED does not mean COMPLETED.

Use a documented task lifecycle.

**Beta Independent Verification:**
Beta must directly verify implementation rather than trust Gamma's reports:
- **Direct:** Beta executed test/command and observed result
- **Secondary Evidence:** Beta reviewed Gamma's recorded output (commands, logs, artifacts)
- **Not Verified:** No evidence available; marked explicitly
- **Failed:** Evidence shows failure

Never claim tests passed without evidence. Mark unavailable checks NOT VERIFIED.

Reference: `docs/governance/engineering-quality-gates.md` for full verification procedure.

---

## PHASE 11: DOCUMENTATION UPDATES

Update existing Markdown files where appropriate.

Prefer existing files and directories.

Create new files only when necessary.

Ensure:
- No conflicting rules.
- No unnecessary duplication.
- No broken Markdown references.
- Clear ownership boundaries.
- Explicit approval requirements.
- Consistent terminology.
- Token-efficient instructions.
- Reusable project-agnostic standards.

Preserve the existing framework structure unless restructuring is justified.

---

## PHASE 12: VALIDATION AND FINAL REPORT

After making changes:

1. Validate Markdown structure.
2. Validate internal file references.
3. Check role consistency.
4. Check approval boundaries.
5. Check task lifecycle consistency.
6. Check session recovery behavior.
7. Check Git safety rules.
8. Identify remaining gaps.
9. Provide a list of changed files.
10. Explain why each file changed.

FINAL REPORT MUST INCLUDE:

- Existing framework version identified
- Files inspected
- Files modified
- Files created
- Requirements incorporated
- Existing behavior preserved
- Conflicts resolved
- Validation performed
- Remaining risks
- Pending Alpha decisions

**Templates:**
- `templates/checkpoint-record-template.md` — Final checkpoint verification
- `templates/migration-checklist-template.md` — If framework migration
- `templates/session-handoff-template.md` — Session state for next session

---

## MANDATORY GIT SAFETY

Before modifications:

- Inspect Git status and current branch.
- Preserve existing uncommitted work.
- Do not overwrite unrelated changes.
- Use a separate feature branch if the directory is a Git repository.
- Never push directly to main.
- Do not force push.
- Do not create commits without Alpha approval.
- Do not delete existing files without justification.

If the directory is not a Git repository, do not initialize Git automatically.

---

## EXECUTION INSTRUCTIONS

You are authorized to inspect and update the existing Markdown framework according to the requirements above.

Do not stop after producing an analysis.

Perform the necessary file updates.

Do not modify unrelated application source code.

If a major architectural or structural change is necessary, document the recommendation and request Alpha approval before applying it.

After implementation, provide a detailed change summary and validation report.

Do not claim validation was performed unless it was actually executed.