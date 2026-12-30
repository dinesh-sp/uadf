# Architecture Standards

**Phase 2.3:** Beta compares 2–3 meaningful architecture options when available, with simplicity, cost/complexity, scalability, security, maintenance, and trade-offs; recommends one. Alpha selects and approves before finalization.

- Prefer the simplest architecture satisfying approved requirements.
- Define component boundaries, data ownership, dependencies, interfaces, and failure behavior.
- Document alternatives and reasons in `docs/decisions/architecture-decisions.md`.
- Do not hardcode a monolith, microservices, language, or database into UADF.
- Reuse approved architecture for routine features; reopen only for material changes with Alpha approval.
