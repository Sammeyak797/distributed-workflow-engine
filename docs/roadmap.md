# Roadmap — Distributed Workflow Engine

## Milestones

### Milestone 1 — Foundation
- Phase 0: Planning (this doc set)
- Phase 1: Project setup (npm workspaces, NestJS apps, Angular, Docker, Mongo, Redis, Swagger, health check)
- Phase 2: Auth (JWT, refresh tokens, RBAC)
- Phase 3: Workflow CRUD + versioning
- Phase 4: Node system
- Phase 5: Workflow builder API

### Milestone 2 — Execution Core
- Phase 6: Execution engine (start/pause/resume/stop/cancel/retry, node-by-node execution)
- Phase 7: Queue engine (BullMQ: priority/delayed/retry/dead-letter)
- Phase 8: Worker service (registration, heartbeat, capabilities, concurrency)

### Milestone 3 — Resilience
- Phase 9: Scheduler (cron, delayed, recurring, timeout/expiration)
- Phase 10: Retry engine (linear/exponential/fixed/custom, circuit breaker)
- Phase 11: Failure recovery (idempotency, lease, lock, checkpoint recovery)
- Phase 12: Parallel execution (fork/join/barrier/synchronization)

### Milestone 4 — Observability
- Phase 13: Monitoring dashboard (Angular: executions, workers, queues, logs, stats)
- Phase 14: Real-time events (Socket.io)
- Phase 15: Notifications (Email/Webhook/Slack/Teams/Discord)
- Phase 16: Audit logs
- Phase 17: Analytics (success rate, avg runtime, worker utilization)

### Milestone 5 — Production Hardening
- Phase 18: Workflow versioning polish (immutability, rollback, compare, publish)
- Phase 19: Import/export (JSON/YAML/ZIP + validation)
- Phase 20: Production features (caching, rate limiting, compression, Helmet, CORS, security headers, request/correlation IDs)
- Phase 21: Observability (structured logs, metrics, tracing hooks, health endpoints)
- Testing pass, documentation pass, deployment (Docker Compose)

## Working Rules (carried from planning)

- One feature at a time; every feature compiles before starting the next.
- Every feature ships with Service, Controller, Module, DTO, Schema, Repository, Tests.
- No business logic in controllers. No direct MongoDB access outside repositories.
- Dependency injection everywhere. All config in `.env`.
- Commits follow Conventional Commits, pushed directly to `main` (no feature branches for
  this project — confirmed).

## Definition of Done (per phase)

1. Code compiles, lints clean.
2. Unit tests for services, integration tests for controllers.
3. Swagger reflects new endpoints.
4. README/docs updated if the phase changes architecture or setup steps.
5. Manually verified against the sequence diagram(s) for that phase, where applicable.
