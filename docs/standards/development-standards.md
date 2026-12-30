# Development Standards

**Phase 0.5:** Beta proposes relevant standards and optional improvements, explains benefits/risks and consequences of skipping, and obtains Alpha approval. Record project-specific choices in `PROJECT-CONFIG.md`.

- Keep changes small, readable, modular, and consistent with existing conventions.
- Use descriptive names, explicit error handling, input validation, and clear boundaries.
- Avoid unnecessary abstractions, dependencies, and unrelated refactors.
- Add focused tests; use TDD where appropriate (red → green → refactor).
- Never embed secrets or claim unexecuted checks passed.
- Review diffs and update documentation affected by behavior changes.

Technology-specific linting, formatting, and coding conventions belong in project configuration, not this generic standard. Material changes require Alpha approval.
