# Development Standards

**Phase 0.5:** Beta proposes relevant standards and optional improvements, explains benefits/risks and consequences of skipping, and obtains Alpha approval. Record project-specific choices in `PROJECT-CONFIG.md`.

- Keep changes small, readable, modular, and consistent with existing conventions.
- Use descriptive names, explicit error handling, input validation, and clear boundaries.
- Avoid unnecessary abstractions, dependencies, and unrelated refactors.
- Add focused tests; use TDD where appropriate (red → green → refactor).
- Never embed secrets or claim unexecuted checks passed.
- Review diffs and update documentation affected by behavior changes.

Technology-specific linting, formatting, and coding conventions belong in project configuration, not this generic standard. Material changes require Alpha approval.

## Code Quality and Maintainability (Phase 6)

All generated or modified code must be:
- **Readable** - Clear structure, obvious intent
- **Understandable** - Another qualified developer can comprehend it
- **Maintainable** - Easy to modify without introducing defects
- **Testable** - Units can be isolated and verified
- **Secure** - No vulnerabilities by construction
- **Consistent** - Follows project conventions
- **Appropriately extensible** - Open for extension, closed for modification

### Principles
- **SOLID** - Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion
- **DRY** - Don't Repeat Yourself (but avoid premature abstraction)
- **KISS** - Keep It Simple, Stupid
- **Separation of Concerns** - Distinct responsibilities in distinct modules
- **YAGNI** - You Aren't Gonna Need It (don't build for hypothetical futures)

### Requirements
- Meaningful naming (variables, functions, classes, files)
- Focused functions and classes (single purpose, small)
- Consistent formatting (enforced by linter/formatter)
- Appropriate abstractions (not too many, not too few)
- Minimal unnecessary dependencies
- Clear business logic (separated from infrastructure)
- Appropriate error handling (expected vs unexpected)
- No unexplained magic values (use constants with names)
- No unnecessary duplication
- No unrelated refactoring (stay in scope)

Code should be understandable to another qualified software developer.

### Comments
Require meaningful comments for:
- Complex business rules
- Non-obvious algorithms
- Architectural decisions
- Important assumptions
- Workarounds
- Security-sensitive logic

Comments should explain **WHY** rather than merely WHAT. Avoid unnecessary comments on obvious code. Keep comments synchronized with implementation.