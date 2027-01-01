# Workflow Safeguards (Phase 9)

Implement or strengthen these 12 safeguards to prevent common workflow failures.

## 1. AGENTS.md Bootstrap Validation
On every session start, verify AGENTS.md exists and is the authoritative entry point. Validate it references all current governance and phase files correctly. Fail fast if missing or corrupted.

## 2. Authoritative State Synchronization
Before any work, synchronize local state with repository Markdown files. Verify no drift between session memory and persisted records in:
- `docs/decisions/human-approvals.md`
- `docs/decisions/architecture-decisions.md`
- `docs/decisions/change-log.md`
- `docs/tracking/phase-checkpoints.md`
- `docs/tracking/gap-register.md`
- `docs/tracking/checkpoint-evidence.md`
- `docs/tracking/requirements-traceability.md`

## 3. Interrupted Task Recovery
When work is interrupted, record the exact checkpoint per `templates/checkpoint-record-template.md`:
- Current phase and activity ID
- Task ID and step
- Evidence recorded so far
- Git branch and commit
- Open gaps and blockers
- Active approvals and decisions

On resume: verify repository state and current decisions before continuing; do not repeat prior approvals without a material trigger. Do not invent results or claim access to unavailable files. Never automatically repeat interrupted work.

**Template:** `templates/checkpoint-record-template.md` (CHK-___)
**Handoff:** `templates/session-handoff-template.md` (SES-___)

## 4. Concurrent AI Session Protection
Prevent conflicting edits by tracking file ownership per session per `templates/ownership-map-template.md`. Use `docs/tracking/phase-checkpoints.md` to coordinate active tasks. Report conflicts before editing shared files. Each activity has one accountable execution owner.

**Session Identification:** Each session has unique Session ID (SES-YYYYMMDD-HHMMSS-RANDOM) recorded in session handoff and ownership map.

**File Ownership Protocol:**
1. Before editing any file, check ownership map — is file assigned to another session?
2. If unassigned: claim ownership by adding entry → Beta approves
3. If assigned to same session: proceed
4. If assigned to different session: STOP → Report conflict to Beta

**Conflict Resolution:**
- Two sessions need same file → Beta reassigns task boundaries
- Session A modified file owned by Session B → Beta investigates; reassign or revert
- Merge conflict on shared file → Integration owner (Beta) resolves

**Template:** `templates/ownership-map-template.md`

## 5. Task Dependency Validation
Before starting a task, verify all dependency tasks are COMPLETED with evidence. Do not start tasks with unmet dependencies. Check:
- Parent requirement approval status
- Predecessor task completion evidence
- Required approvals recorded
- Architecture/standards decisions finalized

## 6. Approval Traceability
Every material change must link to an explicit Alpha approval ID before implementation. AI recommendations are not approvals. Record in `docs/decisions/human-approvals.md`:
- Approval ID
- Date/reference
- Related requirement/task/change
- Decision requested
- Options/recommendation
- Alpha decision
- Conditions
- Affected docs
- Status

Rejected and superseded decisions are recorded without deleting history.

## 7. Small-Model Task Scope Validation
Ensure each Gamma task is small enough for less capable AI models to execute reliably. Each task brief must contain:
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

**Task Numbering Convention:** `CR-{requirement_number}-TASK-{sequence_number}` (project-scoped, zero-padded to 3 digits). Example: `CR-001-TASK-003` = Change Request 1, Task 3.

## 8. Framework Version Compatibility
Before adopting a new framework version, Beta must validate compatibility with existing project decisions, architecture, standards, and task implementations. Document migration impact and obtain Alpha approval for material changes. Record in `VERSION.md` and `PROJECT-CONFIG.md`.

## 9. Failed Implementation Recovery
After a failed implementation attempt, record the failure evidence, analyze root cause, and present Beta recommendation with options before retry. Do not retry the same approach without modification. Escalate after repeated failures. Update `docs/tracking/gap-register.md` with resolution.

## 10. Acceptance Evidence Tracking
Every acceptance criterion must have linked test evidence. Record in `docs/tracking/checkpoint-evidence.md`:
- Evidence ID
- Activity/task ID
- Evidence type
- Location/command
- Observed result
- Verified by
- Date/reference
- Limitations

Distinguish direct execution from reported results. Unrun tests must be BLOCKED, never PASS.

**Verification Levels (for Review Reports):**
- **Direct:** Beta executed test/command and observed result
- **Secondary Evidence:** Beta reviewed Gamma's recorded output (commands, logs, artifacts)
- **Not Verified:** No evidence available; marked explicitly
- **Failed:** Evidence shows failure

## 11. Repository State Validation
Validate repository state before and after changes:
- No unauthorized commits
- No uncommitted secrets or generated clutter
- No conflicting changes from concurrent sessions
- Working tree clean or only task-related changes
- Branch matches task brief

## 12. Workflow Versioning and Migration Safety
When updating workflow phases or governance, preserve backward compatibility for active tasks. Document migration path and obtain Alpha approval before applying to in-flight work. Update `VERSION.md` with change summary and migration notes.

**Migration Checklist:** `templates/migration-checklist-template.md` (MIG-___)

**Mixed-Version Handling:**
- Project registry tracks framework version per project
- Each project uses version-pinned framework files or submodules
- Governance, templates, tracking are version-specific per project
- Active tasks on old version complete on old version; new tasks use new version
- No automatic migration of in-flight work without Alpha approval