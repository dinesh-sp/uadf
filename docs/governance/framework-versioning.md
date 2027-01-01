# Framework Versioning

UADF framework versions are independent of application versions. Each project pins its adopted UADF version in `PROJECT-CONFIG.md`.

- Record baseline, change summary, approval, and migration notes in `VERSION.md`.
- A framework update does not automatically change existing applications.
- Beta assesses impact before recommending adoption; Alpha approves material adoption changes.
- Preserve prior decision references and avoid silently rewriting historical approvals.

## Migration Checklist
Use `templates/migration-checklist-template.md` (MIG-___) for all framework version migrations.

## Mixed-Version Handling
- Project registry tracks framework version per project
- Each project uses version-pinned framework files or submodules
- Governance, templates, tracking are version-specific per project
- Active tasks on old version complete on old version; new tasks use new version
- No automatic migration of in-flight work without Alpha approval

## Safeguard: Framework Version Compatibility (Phase 9, Safeguard 8)
Before adopting a new framework version, Beta must validate compatibility with existing project decisions, architecture, standards, and task implementations. Document migration impact per migration checklist and obtain Alpha approval for material changes.