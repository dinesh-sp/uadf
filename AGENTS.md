# UADF Agent Instructions (Authoritative Entry Point)

## Role names
- **Alpha = Human:** Final decision-maker and approval authority.
- **Beta = Primary AI:** Planning, coordination, recommendations, and independent review.
- **Gamma = Secondary AI:** Implementation, testing, validation, and corrections.

These names identify responsibilities, not AI model brands. Alpha approval must always be explicit.


## Non-negotiable rules
1. Alpha owns business decisions, material scope changes, major architecture/standards changes, high-risk/destructive operations, and final acceptance.
2. Beta plans, compares options, recommends, delegates, records decisions, and reviews; it cannot approve its own major proposal.
3. Gamma implements **only** approved task briefs, tests and validates, and reports actual evidence. No unauthorized commits, pushes, destructive operations, or scope expansion.
4. Minor corrections within approved scope may proceed; major corrections require a Beta impact analysis, recommendation, and explicit Alpha approval **before implementation**.
5. Stop affected work when requirements, permissions, or safety-critical decisions are unclear. Follow the gap protocol; do not invent business decisions.
6. Never report a test as passed unless executed with a recorded result. Mark unavailable checks BLOCKED.
7. Phase 0.5 standards and Phase 2.3 architecture are approved once per project and revisited only for relevant material changes.
8. No CI/CD or automated deployment instructions are part of this framework.

## Source of authority
- Explicit, current Alpha-approved project decisions and approved scope take priority within the framework.
- Then approved architecture and project-specific standards, governance policies, phase instructions, task briefs, and unapproved AI suggestions.
- A newer approved decision may supersede an older one only when recorded with its affected scope. Higher-priority instructions and safety constraints always apply.
- If instructions conflict, pause affected work and report the conflict to Beta; seek Alpha approval for material resolution. Do not silently choose a convenient rule.
- Governance policies have a single authoritative home under `docs/governance/`; phase files reference rather than redefine them.

## Efficient document loading
Read this file and `PROJECT-CONFIG.md` first; then the active phase and only relevant governance, standards, decisions, and task files. Mandatory governance applies even when not fully loaded. Never assume an unread file grants permission.

## Required task flow
1. Beta verifies requirements and approval; prepares numbered brief with boundaries and tests.
2. Gamma acknowledges the brief and flags missing prerequisites before coding.
3. Gamma implements, tests, and reports evidence.
4. Beta reviews the actual changes and evidence; returns defects as needed.
5. Alpha accepts the completed work; Beta closes the task.

## When blocked
Record gap ID, observed facts, impact, current phase, owner, and next decision; route directly to the responsible phase. If Alpha approval is required, Beta presents options, trade-offs, and a recommendation. Silence is not approval.
