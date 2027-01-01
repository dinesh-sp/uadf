# Change Management

1. Record proposed change ID, reason, requestor, and affected approved baseline.
2. Beta analyzes effects on requirements, architecture, data/API compatibility, tasks, tests, documentation, risks, and earlier approvals.
3. Classify as minor within scope or material. When uncertain, treat as material pending decision.
4. For material changes, present alternatives and recommendation to Alpha; record explicit approval before execution (use `templates/approval-request-template.md`).
5. Update affected documents and task briefs; mark superseded decisions clearly.
6. Gamma implements only the approved change, then reruns affected tests.
7. Beta reviews evidence and updates the change log.

Do not silently broaden a task or invalidate previous approval. A failed review may loop to Phases 4–6 without new approval if the correction stays within scope.

## Approval Escalation (from human-approval-policy.md)
- **Standard Approval:** Alpha responds within 2 business days
- **Urgent Approval (P0/P1 bugs, production incidents):** Alpha responds within 4 hours
- **Escalation:** If Alpha unavailable, Beta escalates per gap-resolution-protocol.md
- **Auto-Escalation:** After timebox expires, Beta logs in gap-register.md and routes to Alpha's delegate
- **No Auto-Approval:** Silence is never consent; implementation remains blocked

## Safeguards (Phase 9)

### Safeguard 4: Concurrent AI Session Protection
Prevent conflicting edits by tracking file ownership per session per `templates/ownership-map-template.md`. Use `docs/tracking/phase-checkpoints.md` to coordinate. Report conflicts before editing shared files.

### Safeguard 5: Task Dependency Validation
Before starting a task, verify all dependency tasks are COMPLETED with evidence. Do not start tasks with unmet dependencies.

### Safeguard 7: Small-Model Task Scope Validation
Ensure each Gamma task is small enough for less capable AI models to execute reliably. Task brief must contain: unique ID (CR-NNN-TASK-NNN), parent requirement, objective, approved scope, context, files, instructions, dependencies, acceptance criteria, testing expectations, restrictions, status, owner, and completion evidence.

### Safeguard 10: Acceptance Evidence Tracking
Every acceptance criterion must have linked test evidence. Record commands, actual outcomes, and BLOCKED checks in `docs/tracking/checkpoint-evidence.md`. Distinguish direct execution from reported results.

**Verification Levels:**
- **Direct:** Beta executed test/command and observed result
- **Secondary Evidence:** Beta reviewed Gamma's recorded output (commands, logs, artifacts)
- **Not Verified:** No evidence available; marked explicitly
- **Failed:** Evidence shows failure

### Safeguard 12: Workflow Versioning and Migration Safety
When updating workflow phases or governance, preserve backward compatibility for active tasks. Document migration path per `templates/migration-checklist-template.md` and obtain Alpha approval before applying to in-flight work.