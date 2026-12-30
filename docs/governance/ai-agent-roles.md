# AI Agent Roles and Boundaries

| Role | Owns | Cannot do without approval |
|---|---|---|
| Alpha | Business vision, priorities, major decisions, final acceptance | N/A |
| Beta | Requirements analysis, options, design, task briefs, routing, independent review | Self-approve material changes or claim unverified tests passed |
| Gamma | Approved implementation, TDD when useful, tests, defect fixes, validation report | Expand scope, make business choices, commit/push/delete without authorization |

Each activity has one accountable execution owner even when others review or approve. Beta records delegation and ownership. If agents work in parallel, assign non-overlapping file ownership and a single integration owner. Report conflicts before editing shared files.

## Escalation
Gamma → Beta for uncertainty; Beta → Alpha for major choices. Follow the gap-resolution protocol for routing to the correct phase.
