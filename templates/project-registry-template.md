# Project Registry

> **Purpose:** Authoritative list of all projects using this UADF instance. Exactly one project is ACTIVE at any time.
> **Reference:** Phase 8 Persistent State, AGENTS.md Phase 8 (Multiple Projects)
> **Location:** Root of framework directory (alongside AGENTS.md)

## Registry Metadata
- **Registry Version:** 1.0
- **Last Updated:** 
- **Updated By:** 
- **Active Project ID:** 

---

## Projects

| Project ID | Name | Type | Status | Path | Framework Version | Active Since | Notes |
|---|---|---|---|---|---|---|---|
| PRJ-001 | Example Project | Web App | ACTIVE | ./projects/prj-001/ | UADF v2.6 | 2027-01-01 | Primary project |
| PRJ-002 | Another Project | API Service | INACTIVE | ./projects/prj-002/ | UADF v2.5 | 2026-11-15 | Legacy version |

---

## Active Project Selection Rules

1. **Exactly one project** shall have status `ACTIVE` at any time.
2. The `Active Project ID` field above **must match** one project's Project ID.
3. On session start (AGENTS.md Phase 8), the AI agent **reads this registry** to identify the active project.
4. If `Active Project ID` is empty or invalid, the agent **asks Alpha** to select/confirm the active project.
5. To switch active project: Alpha provides explicit instruction; Beta updates this registry; Gamma does not modify.

## Project Entry Fields

| Field | Description | Required |
|---|---|---|
| Project ID | Unique identifier (format: PRJ-NNN) | Yes |
| Name | Human-readable project name | Yes |
| Type | Web App / API Service / Desktop / Mobile / Library / Other | Yes |
| Status | ACTIVE / INACTIVE / ARCHIVED / ON_HOLD | Yes |
| Path | Relative path to project root (contains PROJECT-CONFIG.md) | Yes |
| Framework Version | UADF version pinned by project (e.g., UADF v2.6) | Yes |
| Active Since | Date project became active (YYYY-MM-DD) | If ACTIVE |
| Notes | Free-form notes, migration status, etc. | No |

## Status Definitions

- **ACTIVE:** Currently being worked on; session recovery resumes this project
- **INACTIVE:** Exists but not current focus; can be activated by Alpha
- **ARCHIVED:** Completed or deprecated; read-only reference
- **ON_HOLD:** Temporarily paused; expected to resume

## Multi-Project Session Protocol

1. **Session Start:** Read registry → identify ACTIVE project → load its PROJECT-CONFIG.md
2. **Project Switch:** Alpha instructs switch → Beta updates registry (Active Project ID, Status fields) → record in session handoff
3. **Concurrent Sessions:** Only ONE session per project at a time. Registry prevents conflicts by making active project explicit.
4. **New Project:** Alpha requests → Beta adds entry with INACTIVE status → Alpha activates when ready

## Verification Checklist (Phase 8.1)

- [ ] Registry file exists at framework root
- [ ] Exactly one project has ACTIVE status
- [ ] Active Project ID matches an ACTIVE project's Project ID
- [ ] Active project's Path contains valid PROJECT-CONFIG.md
- [ ] Active project's Framework Version matches framework baseline or approved migration
- [ ] No duplicate Project IDs
- [ ] All paths are valid and accessible

---

**This registry is the single source of truth for project selection. No environment variables, no implicit defaults.**