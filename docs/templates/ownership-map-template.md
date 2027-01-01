# Task Ownership Map

> **Purpose:** Coordinate file ownership across concurrent AI sessions. Prevent conflicting edits.
> **Reference:** Phase 3.5, Safeguard 4 (Concurrent AI Session Protection), ai-agent-roles.md
> **Updated By:** Beta (owns coordination) | **Consulted By:** All agents before editing

## Session Registry
| Session ID | Agent Role | Project | Active Task(s) | Started | Status |
|---|---|---|---|---|---|
| SES-___ | Beta | PRJ-001 | CR-001-TASK-003 | 2027-01-01 10:00 | ACTIVE |
| SES-___ | Gamma | PRJ-001 | CR-001-TASK-004 | 2027-01-01 10:05 | ACTIVE |

## File Ownership Assignments
> **Rule:** Each file has exactly ONE owner per session. Ownership = write permission.
> **Format:** `path/to/file.ext | Session ID | Agent Role | Task ID | Since`

| File Path | Owner Session | Owner Role | Task ID | Assigned Since | Notes |
|---|---|---|---|---|---|
| src/components/Button.tsx | SES-___ | Gamma | CR-001-TASK-004 | 2027-01-01 10:10 | Primary implementer |
| src/api/users.ts | SES-___ | Gamma | CR-001-TASK-003 | 2027-01-01 10:15 | Backend changes |
| docs/architecture/decisions/ADR-003.md | SES-___ | Beta | CR-001-TASK-003 | 2027-01-01 09:30 | Architecture doc |

## Shared Files (Read-Only for Non-Owners)
> **Rule:** These files may be read by any session but written only by designated owner.
> **Integration Owner:** Single owner for merge/integration of shared files.

| File Path | Integration Owner | Readers | Reason |
|---|---|---|---|
| package.json | SES-___ (Beta) | All | Dependency coordination |
| PROJECT-CONFIG.md | SES-___ (Beta) | All | Config changes need Alpha approval |
| docs/tracking/phase-checkpoints.md | SES-___ (Beta) | All | Checkpoint coordination |

## Conflict Detection Protocol

### Before Editing Any File
1. **Check this ownership map** - Is file assigned to another session?
2. **If unassigned:** Claim ownership by adding entry → Beta approves
3. **If assigned to same session:** Proceed
4. **If assigned to different session:** STOP → Report conflict to Beta

### Conflict Resolution
| Conflict Type | Resolution |
|---|---|
| Two sessions need same file | Beta reassigns task boundaries; one session waits or takes different task |
| Session A modified file owned by Session B | Beta investigates: if Session B's work superseded, reassign; else revert Session A |
| Merge conflict on shared file | Integration owner (Beta) resolves; both sessions sync before continuing |

### Escalation
- **Unresolvable conflict:** Beta logs in gap-register.md → Routes to Phase 9 (Safeguard 4)
- **Alpha decision needed:** Beta prepares approval request → Alpha decides ownership

## Ownership Lifecycle
1. **Task Assignment (Phase 3.5):** Beta defines ownership map for new tasks
2. **Task Start:** Gamma claims ownership of assigned files
3. **Task Progress:** Ownership updates reflected in real-time (or at checkpoints)
3. **Task Complete (Phase 7):** Ownership released → files return to "unassigned" or "shared"
4. **Session End:** All ownership released → recorded in session handoff

## Verification Checklist (Phase 9.9, Safeguard 11)
- [ ] No file has multiple writers in same session
- [ ] No file has writers in different sessions
- [ ] All edited files have ownership entries
- [ ] Shared files have designated integration owner
- [ ] Phase-checkpoints.md reflects current active tasks per session
- [ ] Repository state validation (Safeguard 11) passes

---

**This map is the authoritative coordination mechanism. Update before every edit. Conflicts = immediate stop + Beta notification.**