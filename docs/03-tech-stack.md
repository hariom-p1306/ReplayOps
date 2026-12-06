# ReplayOps — Technology Stack

## 1. Backend

- TypeScript: Primary development language.
- Node.js: JavaScript runtime.
- Fastify: HTTP API framework.
- Zod: Runtime schema validation.

## 2. Database

- PostgreSQL: Primary relational database.
- Prisma: ORM and database migration management.
- SQL: Advanced queries and database optimization when required.

## 3. Background Processing

- Redis: Queue infrastructure and temporary coordination.
- BullMQ: Asynchronous job processing, retries and job lifecycle management.

## 4. Frontend

- Next.js: Dashboard application.
- React: UI component development.
- Tailwind CSS: Styling and responsive layouts.

## 5. Testing

- Vitest: Unit and integration testing.
- Testcontainers: Testing against real infrastructure dependencies.
- k6: Load and performance testing.

## 6. DevOps and Infrastructure

- Docker: Application containerization.
- Docker Compose: Local multi-service orchestration.
- GitHub Actions: Continuous integration and delivery.

## 7. Logging and Observability

- Pino: Structured application logging.
- OpenTelemetry: Instrumentation and distributed tracing.
- Prometheus: Metrics collection.
- Grafana: Optional metrics visualization.

## 8. Architecture Decision

The initial implementation will use a modular monolith with separate background workers.

Microservices and Kafka are intentionally excluded from the initial scope to reduce operational complexity.

## 9. Technology Selection Principles

- Prefer maintainable and well-supported technologies.
- Keep infrastructure complexity proportional to project requirements.
- Prioritize reliability, security and testability.
- Avoid introducing tools without a clear engineering requirement.