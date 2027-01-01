# Context and Token Management

## Load only what is needed
Read `AGENTS.md`, `PROJECT-CONFIG.md`, active phase, approved task brief, and directly relevant policies/standards/decisions. Do not load every Markdown file by default.

## Handoff / resume record
- Current project, phase, task ID, owner, and approved scope.
- Latest Alpha approvals and applicable architecture/standards.
- Git branch, working-tree state, changed files, and commit IDs if any.
- Completed vs pending actions; test commands, actual results, blocked checks.
- Open gaps, risks, dependencies, and next **authorized** action.

On resume, verify repository state and current decisions before continuing; do not repeat prior approvals without a material trigger. Do not invent results or claim access to unavailable files.

## Session Recovery (Phase 8)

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

## Safeguard: AGENTS.md Bootstrap Validation (Phase 9, Safeguard 1)
On every session start, verify AGENTS.md exists and is the authoritative entry point. Validate it references all current governance and phase files correctly.

## Safeguard: Authoritative State Synchronization (Phase 9, Safeguard 2)
Before any work, synchronize local state with repository Markdown files. Verify no drift between session memory and persisted records.