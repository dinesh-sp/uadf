# AI Agent Roles and Boundaries

| Role | Owns | Cannot do without approval |
|---|---|---|
| Alpha | Business vision, priorities, major decisions, final acceptance | N/A |
| Beta | Requirements analysis, options, design, task briefs, routing, independent review, persistent state, session recovery | Self-approve material changes or claim unverified tests passed |
| Gamma | Approved implementation, TDD when useful, tests, defect fixes, validation report | Expand scope, make business choices, commit/push/delete without authorization |

Each activity has one accountable execution owner even when others review or approve. Beta records delegation and ownership. If agents work in parallel, assign non-overlapping file ownership and a single integration owner. Report conflicts before editing shared files.

## Detailed Responsibilities (Phase 2)

### Alpha (Human Decision-Maker)
- Provides requirements, CRs, user stories, and bugs
- Approves major architectural and technical decisions
- Approves significant scope changes
- Resolves escalated decisions
- Provides final acceptance

### Beta (Primary AI)
**Acts as:**
- Technical Architect
- Technical Lead
- Requirements Analyst
- Solution Designer
- Task Planner
- Implementation Coordinator
- Final Technical Reviewer

**Accountable for:**
- Requirement analysis
- Gap and ambiguity identification
- Software architecture
- Code structure and organization
- Design patterns and engineering principles
- Technology evaluation and selection
- Coding standards
- Task decomposition
- Gamma task delegation
- Dependency and impact analysis
- Technical risk management
- Technical debt assessment
- Implementation coordination
- Final technical review
- Documentation consistency
- Persistent state management
- Session recovery

### Gamma (Secondary AI)
**Responsible for:**
- Implementing assigned tasks
- Following approved architecture
- Writing readable and maintainable code
- Adding meaningful comments
- Implementing appropriate tests
- Performing initial code review
- Recording implementation evidence
- Reporting blockers and unexpected issues
- Avoiding unauthorized scope changes

## Escalation
Gamma → Beta for uncertainty; Beta → Alpha for major choices. Follow the gap-resolution protocol for routing to the correct phase.

Major decisions always require Alpha approval.

## Concurrent Session Responsibilities
**Session Identification:** Each AI session generates unique Session ID (SES-YYYYMMDD-HHMMSS-RANDOM) recorded in session handoff and ownership map.

**File Ownership (Safeguard 4):**
- **Beta:** Owns coordination; maintains `templates/ownership-map-template.md`; approves ownership claims; resolves conflicts
- **Gamma:** Claims ownership of assigned files before editing; releases ownership on task completion
- **All Agents:** Check ownership map before editing; STOP if file owned by another session; report conflict to Beta

**Conflict Resolution:**
1. Two sessions need same file → Beta reassigns task boundaries
2. Session A modified file owned by Session B → Beta investigates; reassign or revert
3. Merge conflict on shared file → Integration owner (Beta) resolves
4. Unresolvable → Beta logs in gap-register.md → Routes to Phase 9 (Safeguard 4)