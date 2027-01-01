# Git Governance

- Inspect branch and working tree before changes; avoid overwriting unrelated work.
- Use meaningful branch and commit names selected for the project.
- No commits or pushes without Alpha authorization or a previously approved explicit policy.
- Never force-push, hard-reset, delete branches, rewrite shared history, or remove data without explicit authorization and risk explanation.
- Keep changes focused to task scope; review diffs and exclude secrets, generated clutter, and unrelated files.
- Record commit identifiers and test evidence in implementation reports when authorized commits occur.
- If a conflict or migration-history mismatch occurs, stop destructive recovery and escalate with facts.

## Concurrent Session Git Safety (Safeguard 4, 11)
- **File Ownership:** Check `templates/ownership-map-template.md` before editing; claim ownership before write
- **Branch Isolation:** Each session works on separate feature branch per task
- **No Direct Push:** Never push directly to main (Mandatory Git Safety)
- **Conflict Detection:** Repository state validation checks for conflicting changes from concurrent sessions
- **Ownership Release:** On task complete (Phase 7), ownership released; files return to unassigned/shared

## Mandatory Git Safety (Phase 12 / Execution Instructions)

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

## Safeguard: Repository State Validation (Phase 9, Safeguard 11)
Validate repository state before and after changes. Ensure no unauthorized commits, no uncommitted secrets, and no conflicting changes from concurrent sessions.