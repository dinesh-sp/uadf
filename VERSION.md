# Framework Version

- **Name:** Universal AI Development Framework
- **Approved design baseline:** v2.6.1
- **Status:** Design approved; file contents are an implementation reviewed against the v2.6.1 baseline. All Critical/High gaps from independent validation corrected and approved.
- **Scope:** Development lifecycle only; excludes CI/CD and automated deployment.

## Change history
| Version | Summary | Approval |
|---|---|---|
| v2.5 | Eight phases, governance, evidence checkpoints, change control, gap resolution, and document consistency | Approved as design by Alpha |
| v2.6 | Added backend/frontend engineering standards, 12 workflow safeguards, engineering quality gates, persistent state/session recovery, enhanced task decomposition, and validation/final report phase | Approved as design by Alpha |
| v2.6.1 | Corrected Critical/High gaps: session handoff template, project registry, file ownership tracking, session identification, Beta verification procedure, implementation prompt template, task numbering convention, bug report template, ownership mapping, approval escalation, checkpoint recording, migration checklist, mixed-version handling | Approved by Alpha (APR-20270101-001) |

## Updating
Follow `docs/governance/framework-change-policy.md`. Do not silently change the baseline. Each application pins its adopted framework version in `PROJECT-CONFIG.md`.