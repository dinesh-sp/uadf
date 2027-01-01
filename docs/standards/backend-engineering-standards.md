# Backend Engineering Standards

**Phase 4:** Beta evaluates appropriate framework-specific practices for backend applications. Select components according to actual project needs.

## Technology Evaluation (Examples)

### ASP.NET Core
- Supported framework versions (LTS preferred)
- Dependency Injection
- Middleware pipeline
- Authentication (JWT, OAuth, OpenID Connect)
- Authorization (policy-based, resource-based)
- Centralized exception handling
- Input validation (FluentValidation, Data Annotations)
- API contracts (OpenAPI/Swagger)
- REST API conventions (versioning, pagination, filtering)
- OpenAPI documentation
- Entity Framework Core or suitable alternatives (Dapper, Marten)
- Database transaction management
- Database migration safety (idempotent, reversible)
- Structured logging (Serilog, structured JSON)
- Configuration and options patterns
- Secure secret management (Azure Key Vault, AWS Secrets Manager, env vars)
- Caching (distributed, in-memory, hybrid)
- Background processing (Hangfire, MassTransit, hosted services)
- Concurrency handling (optimistic, pessimistic)
- Idempotency (for APIs, message processing)
- Retry and timeout policies (Polly)
- Health checks (liveness, readiness, startup)
- Unit and integration testing (xUnit, NUnit, TestContainers)

### Node.js / Express / Fastify
- Supported Node.js versions (LTS)
- Dependency Injection (Inversify, TSyringe)
- Middleware / hook system
- Authentication (Passport, JWT, OAuth)
- Authorization (CASL, custom policies)
- Centralized error handling
- Input validation (Zod, Joi, class-validator)
- API contracts (OpenAPI, tRPC)
- REST / GraphQL / tRPC conventions
- Database (Prisma, Drizzle, TypeORM, Knex)
- Transaction management
- Migration safety
- Structured logging (Pino, Winston)
- Configuration (config, dotenv, Zod-validated)
- Secret management
- Caching (Redis, in-memory)
- Background jobs (BullMQ, Agenda)
- Concurrency control
- Idempotency keys
- Retry/timeout (async-retry, custom)
- Health checks
- Testing (Vitest, Jest, Supertest)

### Python / FastAPI / Django
- Supported Python versions
- Dependency Injection (FastAPI built-in, Django apps)
- Middleware / ASGI
- Authentication (OAuth2, JWT, Django auth)
- Authorization (policy-based, RBAC)
- Exception handling
- Input validation (Pydantic, Django forms/serializers)
- API contracts (OpenAPI auto-generated)
- Database (SQLAlchemy, Django ORM, Tortoise)
- Transaction management
- Migrations (Alembic, Django migrations)
- Structured logging (structlog, stdlib logging)
- Configuration (Pydantic Settings, Django settings)
- Secret management
- Caching (Redis, Django cache)
- Background tasks (Celery, Dramatiq, FastAPI BackgroundTasks)
- Concurrency (asyncio, thread pools)
- Idempotency
- Retry/timeout (tenacity)
- Health checks
- Testing (pytest, httpx, TestContainers)

## General Principles (Apply to All Backends)
- **Simplicity first:** Choose the simplest suitable architecture (Modular Monolith preferred over Microservices unless justified)
- **Observability:** Structured logging, metrics, tracing from day one
- **Security by default:** Validate all inputs, enforce authZ, protect secrets
- **Data integrity:** Transactions, migrations, idempotency
- **Reliability:** Retries, timeouts, circuit breakers, health checks
- **Testability:** Unit tests for logic, integration tests for boundaries, contract tests for APIs
- **Maintainability:** Clear module boundaries, separation of concerns, minimal coupling