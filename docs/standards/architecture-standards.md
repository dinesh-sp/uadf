# Architecture Standards

**Phase 2.3:** Beta compares 2–3 meaningful architecture options when available, with simplicity, cost/complexity, scalability, security, maintenance, and trade-offs; recommends one. Alpha selects and approves before finalization.

- Prefer the simplest architecture satisfying approved requirements.
- Define component boundaries, data ownership, dependencies, interfaces, and failure behavior.
- Document alternatives and reasons in `docs/decisions/architecture-decisions.md`.
- Do not hardcode a monolith, microservices, language, or database into UADF.
- Reuse approved architecture for routine features; reopen only for material changes with Alpha approval.

## Industry Architecture Patterns (Phase 3)
Evaluate these approaches when relevant:
- **Clean Architecture** - Dependency rule, entities/use cases/interface adapters/frameworks
- **Modular Monolith** - Single deployment, clear module boundaries, shared database optional
- **Microservices** - Independent deployability, distributed data, network boundaries (justify complexity)
- **Layered Architecture** - Presentation, business, data access layers (traditional, can create coupling)
- **Hexagonal Architecture** - Ports and adapters, domain isolated from infrastructure
- **Vertical Slice Architecture** - Features as vertical slices, shared kernel minimal
- **Event-Driven Architecture** - Async messaging, event sourcing, CQRS (justify complexity)

## Selection Criteria
| Criterion | Weight | Notes |
|---|---|---|
| Requirements fit | High | Must support functional/non-functional needs |
| Simplicity | High | Prefer fewer moving parts |
| Maintainability | High | Team can understand and modify |
| Scalability | Medium | Match actual, not hypothetical, scale |
| Performance | Medium | Meet measured targets |
| Security | High | Data protection, auth boundaries |
| Complexity | High | Minimize accidental complexity |
| Team capabilities | High | Match team experience |
| Deployment | Medium | Match operational model |
| Operational cost | Medium | Infrastructure, licensing |
| Long-term maintenance | High | Sustainable for project lifetime |

Document the evaluation in `docs/decisions/architecture-decisions.md` with ADR format.