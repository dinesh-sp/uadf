# Compatibility and Data Change Standards

For database, API, file format, and dependency changes:

1. Identify consumers, existing data, backward-compatibility expectations, and failure risks.
2. Evaluate migration/recovery needs and non-destructive alternatives.
3. Record material impact and seek Alpha approval before risky or breaking changes.
4. Validate representative data and affected integrations where feasible.
5. Never force database revision state, delete data, or rewrite history without inspecting actual state and obtaining required authorization.
6. Report unverified compatibility explicitly.

No deployment automation is specified here.
