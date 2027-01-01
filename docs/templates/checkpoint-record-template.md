# Verified Checkpoint Record: CHK-___

> **Purpose:** Record exact verified checkpoint for interrupted task recovery. Created at each phase gate and before session end.
> **Reference:** Safeguard 3 (Interrupted Task Recovery), Phase 8.5, Phase 9.1-9.3
> **Created By:** Beta (validates) | **Recorded By:** Active Agent (Beta/Gamma)

## Checkpoint Identification
- **Checkpoint ID:** CHK-___ (format: CHK-YYYYMMDD-HHMMSS-PHASE-ACTIVITY)
- **Session ID:** SES-___ (link to session-handoff-template.md)
- **Project:** 
- **Date/Time:** 

## Phase & Activity State
- **Current Phase:** (0-12)
- **Current Activity ID:** (e.g., 4.3, 6.1, 9.2)
- **Activity Description:** 
- **Activity Status:** IN_PROGRESS / PASS / BLOCKED / FAIL
- **Phase Gate Status:** All prior activities PASS / Some PENDING/BLOCKED

## Task State
- **Active Task ID:** (e.g., CR-001-TASK-003)
- **Task Status:** PLANNED / ASSIGNED / IN_PROGRESS / IMPLEMENTED / VALIDATING / IN_REVIEW / CORRECTION_NEEDED / ACCEPTED / COMPLETED / BLOCKED / CANCELLED
- **Task Progress:** (percentage or description of completed steps)
- **Completed Steps:** (list of task brief steps done)
- **Remaining Steps:** (list of task brief steps pending)

## Git State
- **Branch:** 
- **HEAD Commit:** 
- **Working Tree:** Clean / Modified
- **Modified Files:** (list if modified)
- **Uncommitted Changes:** (description if any)
- **Stashed Changes:** Yes / No (list if yes)

## Approvals & Decisions
- **Active Approvals:** (Approval IDs from human-approvals.md)
- **Pending Approvals:** (Approval IDs awaiting Alpha)
- **Architecture Decisions:** (ADR IDs active for this task)
- **Standards Decisions:** (Phase 0.5, 4, 5 references)

## Evidence & Verification
- **Evidence IDs Recorded:** (from checkpoint-evidence.md since last checkpoint)
- **Implementation Report:** Yes / No / N/A (Task ID)
- **Validation Report:** Yes / No / N/A (Task ID)
- **Review Report:** Yes / No / N/A (Task ID)
- **Quality Gates Executed:** None / Partial / All (which ones)

## Blockers & Gaps
- **Open Gaps:** (Gap IDs from gap-register.md)
- **Blocked Dependencies:** (Task IDs)
- **External Blockers:** (description)

## Verification (Beta Validates)
- [ ] Phase-checkpoints.md updated for all completed activities
- [ ] Checkpoint-evidence.md has entries for all evidence
- [ ] Gap-register.md reflects current open gaps
- [ ] Human-approvals.md has all required approvals
- [ ] Git state consistent with task status
- [ ] No unauthorized changes in working tree
- [ ] Session handoff can be generated from this checkpoint

## Recovery Instructions
To resume from this checkpoint:
1. Read this checkpoint record
2. Read session handoff (SES-___)
3. Verify repository state matches Git State above
4. Verify approvals still valid (check human-approvals.md)
5. Verify no new gaps/blockers (check gap-register.md)
6. Resume at Phase ___ Activity ___
7. Re-run verification commands: ___

## Sign-Off
- **Recorded By:** 
- **Validated By (Beta):** 
- **Date/Time:** 
- **Checkpoint Type:** Phase Gate / Session End / Interruption / Manual

---

**This is a VERIFIED checkpoint. Beta has validated all state. Recovery starts here.**