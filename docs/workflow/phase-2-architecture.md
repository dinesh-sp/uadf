# Phase 2: Analysis and Architecture Design

**Lead:** Beta

## Entry
Read approved scope, relevant decisions, `AGENTS.md`, and project configuration. Confirm prerequisites and any blocking gaps.

## Activities and checkpoints
| ID | Activity | Responsible | Checkpoint | Evidence |
|---|---|---|---|---|
| 2.1 | Analyze requirements | Beta | Constraints and dependencies identified | Analysis notes |
| 2.2 | Evaluate technology choices | Beta; Alpha approves material choices | Options fit requirements and constraints | Technology decision |
| 2.3 | Design application architecture | Beta recommends; Alpha approves | 2–3 meaningful options compared, recommendation justified, explicit approval | Architecture decision |
| 2.4 | Define database structure | Beta | Entities, relationships, constraints covered if applicable | Data model |
| 2.5 | Design APIs and integrations | Beta | Contracts and errors clear where applicable | Interface specification |
| 2.6 | Establish security considerations | Beta | Relevant authentication, authorization, privacy risks addressed | Security notes |
| 2.7 | Establish performance considerations | Beta | Relevant expectations and bottlenecks noted | Performance notes |
| 2.8 | Document technical decisions | Beta | Rationale, alternatives, approvals recorded | Decision records |

## Exit gate
Architecture supports approved requirements and Alpha-approved major decisions.

## Exception handling
Use `docs/governance/gap-resolution-protocol.md`. Route issues directly to the responsible phase; stop affected work when a material decision is pending. Record PASS/FAIL/PENDING/BLOCKED/N/A with evidence. No silent approvals.

## Outputs
Update `docs/tracking/phase-checkpoints.md`, `docs/tracking/checkpoint-evidence.md`, and related task/decision records. Never mark unperformed work complete.
