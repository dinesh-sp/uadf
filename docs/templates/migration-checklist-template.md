# Framework Migration Checklist: MIG-___

> **Purpose:** Validate compatibility and plan migration when adopting a new UADF version.
> **Reference:** Safeguard 8 (Framework Version Compatibility), Safeguard 12 (Migration Safety), framework-versioning.md
> **When:** Before any project adopts a new UADF framework version
> **Approved By:** Alpha (material changes) | **Executed By:** Beta

## Migration Context
- **Migration ID:** MIG-___
- **Project:** 
- **Current Framework Version:** 
- **Target Framework Version:** 
- **Initiated By:** 
- **Date:** 
- **Alpha Approval ID:** (required for material migration)

## Compatibility Analysis

### 1. Phase Structure Changes
| Current Phase | Target Phase | Compatible? | Impact | Action |
|---|---|---|---|---|
| Phase 0 | Phase 0 | Yes/No |  |  |
| Phase 1 | Phase 1 | Yes/No |  |  |
| Phase 2 | Phase 2 | Yes/No |  |  |
| Phase 3 | Phase 3 | Yes/No |  |  |
| Phase 4 | Phase 4 | Yes/No |  |  |
| Phase 5 | Phase 5 | Yes/No |  |  |
| Phase 6 | Phase 6 | Yes/No |  |  |
| Phase 7 | Phase 7 | Yes/No |  |  |
| N/A | Phase 8 | New |  |  |
| N/A | Phase 9 | New |  |  |
| N/A | Phase 10 | New |  |  |
| N/A | Phase 11 | New |  |  |
| N/A | Phase 12 | New |  |  |

### 2. Governance Policy Changes
| Policy | Current Version | Target Version | Compatible? | Breaking? | Migration Action |
|---|---|---|---|---|---|
| ai-agent-roles.md |  |  |  |  |  |
| human-approval-policy.md |  |  |  |  |  |
| git-governance.md |  |  |  |  |  |
| gap-resolution-protocol.md |  |  |  |  |  |
| framework-versioning.md |  |  |  |  |  |
| framework-change-policy.md |  |  |  |  |  |
| workflow-safeguards.md | N/A |  | New | N/A | Adopt |
| engineering-quality-gates.md | N/A |  | New | N/A | Adopt |
| context-management.md |  |  |  |  |  |
| change-management.md |  |  |  |  |  |
| dependency-management.md |  |  |  |  |  |
| decision-reuse-policy.md |  |  |  |  |  |
| work-interruption-policy.md |  |  |  |  |  |

### 3. Standards Changes
| Standard | Current | Target | Compatible? | Action |
|---|---|---|---|---|
| architecture-standards.md |  |  |  |  |
| backend-engineering-standards.md | N/A |  | New | Adopt if backend |
| frontend-engineering-standards.md | N/A |  | New | Adopt if frontend |
| development-standards.md |  |  |  |  |
| testing-standards.md |  |  |  |  |
| security-standards.md |  |  |  |  |
| documentation-standards.md |  |  |  |  |
| compatibility-standards.md |  |  |  |  |

### 4. Template Changes
| Template | Current | Target | Compatible? | Migration Action |
|---|---|---|---|---|
| task-brief-template.md |  |  |  |  |
| requirement-template.md |  |  |  |  |
| implementation-report-template.md |  |  |  |  |
| validation-report-template.md |  |  |  |  |
| review-report-template.md |  |  |  |  |
| approval-request-template.md |  |  |  |  |
| gap-report-template.md |  |  |  |  |
| project-initialization-template.md |  |  |  |  |
| session-handoff-template.md | N/A |  | New | Create |
| project-registry-template.md | N/A |  | New | Create |
| implementation-prompt-template.md | N/A |  | New | Create |
| bug-report-template.md | N/A |  | New | Create |
| ownership-map-template.md | N/A |  | New | Create |
| architecture-proposal-template.md |  |  |  |  |

### 5. Tracking Structure Changes
| Tracking File | Current | Target | Compatible? | Data Migration Needed? |
|---|---|---|---|---|
| phase-checkpoints.md | 8 phases | 12 phases |  | Yes - add Phase 8-12 rows |
| gap-register.md |  |  |  |  |
| checkpoint-evidence.md |  |  |  |  |
| requirements-traceability.md |  |  |  |  |
| risk-register.md |  |  |  |  |

### 6. Decision Register Changes
| Decision File | Current | Target | Compatible? | Data Migration Needed? |
|---|---|---|---|---|
| human-approvals.md |  |  |  |  |
| change-log.md |  |  |  |  |
| architecture-decisions.md |  |  |  |  |

## Active Task Impact Assessment
> **Critical:** Active tasks must not be broken by migration.

| Active Task ID | Current Phase | Current Status | Migration Impact | Handling |
|---|---|---|---|---|
|  |  |  | None / Low / Medium / High | Complete / Pause / Migrate / Restart |

## Migration Plan

### Phase 1: Preparation (Read-Only)
- [ ] Backup current framework files
- [ ] Backup project-specific files (PROJECT-CONFIG.md, decisions, tracking)
- [ ] Create migration branch
- [ ] Document all customizations to framework files

### Phase 2: Framework Update
- [ ] Update framework files to target version
- [ ] Update VERSION.md with migration entry
- [ ] Update PROJECT-CONFIG.md framework version field

### Phase 3: Project Adaptation
- [ ] Update phase-checkpoints.md (add Phase 8-12 rows)
- [ ] Create missing templates (session-handoff, project-registry, etc.)
- [ ] Update task briefs to new template format (if changed)
- [ ] Migrate tracking data to new structure
- [ ] Update decision registers (if schema changed)

### Phase 4: Validation
- [ ] Run Phase 12 validation checks
- [ ] Verify all active tasks still executable
- [ ] Verify session recovery works (Phase 8)
- [ ] Verify safeguards execute (Phase 9)
- [ ] Verify quality gates execute (Phase 10)

### Phase 5: Alpha Acceptance
- [ ] Alpha reviews migration impact
- [ ] Alpha approves migration
- [ ] Merge migration branch
- [ ] Update project registry

## Rollback Plan
- **Trigger:** Validation fails / Active task broken / Alpha rejects
- **Action:** Revert to backup branch; restore PROJECT-CONFIG.md version
- **Verification:** Confirm pre-migration state fully restored
- **Communication:** Notify all agents; update project registry

## Mixed-Version Handling (If Supporting Multiple Versions)
> **Only if** project registry has projects on different versions simultaneously.

| Project ID | Framework Version | Isolation Method | Notes |
|---|---|---|---|
|  |  | Separate dir / Separate branch / Container |  |

- **Framework Files:** Each project uses its own copy or version-pinned submodule
- **Governance:** Version-specific governance applies per project
- **Templates:** Version-specific templates per project
- **Tracking:** Separate tracking per project (or namespaced)

## Verification Sign-Off
- **Beta Analysis Complete:** Yes / No | Date: | By: 
- **Alpha Approval:** Yes / No | Approval ID: | Date: 
- **Migration Executed:** Yes / No | Date: | By: 
- **Post-Migration Validation:** PASS / FAIL | Date: | By: 

---

**No migration proceeds without Alpha approval. Active tasks protected per Safeguard 12.**