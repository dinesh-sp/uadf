# External Dependency Management

Before introducing or upgrading a package, SDK, API, or service, Beta/Gamma must check purpose, license constraints, compatibility, maintenance/security concerns, data-sharing implications, and alternatives appropriate to the project.

Routine compatible changes within an approved brief may proceed. Material dependencies, cost commitments, external data access, or breaking changes require Beta impact analysis and Alpha approval. Record chosen versions and validation evidence in project documentation; never insert credentials into Markdown files.

## Backend Dependencies (Phase 4)
For backend applications, evaluate:
- Framework versions and LTS status
- Database providers and ORM tools
- Authentication/authorization libraries
- Caching solutions
- Message queue / event streaming
- Monitoring and observability
- Testing frameworks

## Frontend Dependencies (Phase 5)
For frontend applications, evaluate:
- UI component libraries
- State management solutions
- Data fetching / API clients
- Form validation libraries
- Routing solutions
- Build tools and bundlers
- Testing frameworks
- Linting and formatting tools