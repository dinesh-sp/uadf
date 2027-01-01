# Documentation Standards

- Use clear Markdown headings, stable IDs, and links to authoritative documents.
- Each decision states owner, status, rationale, approval reference, and affected scope.
- Every task records objective, acceptance criteria, implementation, test evidence, review outcome, and closure status.
- Distinguish facts, assumptions, recommendations, and unverified claims.
- Update only affected docs; avoid duplicate rules and stale copies.
- Never store secrets or sensitive user data in logs, templates, or reports.
- Document N/A checkpoint reasons and BLOCKED test explanations.

## Phase 11: Documentation Updates

When updating documentation, ensure:
- **No conflicting rules** - Cross-reference check passes; single source of truth per topic
- **No unnecessary duplication** - Consolidate overlapping content; reference don't copy
- **No broken Markdown references** - All internal links resolve; external links valid
- **Clear ownership boundaries** - Each file/section has clear owner (Alpha/Beta/Gamma)
- **Explicit approval requirements** - Material changes reference approval IDs
- **Consistent terminology** - Glossary/terms consistent across files
- **Token-efficient instructions** - Progressive loading supported; context map provided
- **Reusable project-agnostic standards** - Standards separable from project config

## Progressive Context Loading Map
- **Always load:** `AGENTS.md`, `PROJECT-CONFIG.md`
- **Active phase:** Current phase document
- **Governance:** Only relevant policies (referenced by phase)
- **Standards:** Only applicable standards (referenced by phase/task)
- **Decisions:** Only relevant approvals/architecture decisions
- **Tasks:** Only active task brief and dependencies
- **Tracking:** Only current phase checkpoints and open gaps
- **Documentation Sync Checkpoint:** Phase 3.9 evidence (pre-Phase 4 synchronization)

Do not load every Markdown file by default.

## Documentation Update Rules (Reference: `docs/governance/framework-change-policy.md`)
- Update existing Markdown files where appropriate.
- Prefer existing files and directories.
- Create new files only when necessary.
- Preserve the existing framework structure unless restructuring is justified.
- Archive superseded decisions (mark, don't delete).

## New Templates Added (v2.6 Corrections)
- `templates/session-handoff-template.md` — Session recovery
- `templates/project-registry-template.md` — Multi-project management
- `templates/implementation-prompt-template.md` — Beta→Gamma handoff
- `templates/bug-report-template.md` — Bug decomposition
- `templates/ownership-map-template.md` — Concurrent session coordination
- `templates/checkpoint-record-template.md` — Verified checkpoints
- `templates/migration-checklist-template.md` — Framework migration
- `templates/approval-request-template.md` — Updated with urgency/escalation