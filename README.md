# Distributed Workflow Engine

A production-grade workflow orchestration engine (Temporal / Netflix Conductor / Camunda /
AWS Step Functions style) built to demonstrate distributed systems fundamentals: queue
processing, event-driven architecture, scheduling, retry logic, worker registration and
heartbeats, workflow versioning, monitoring, and fault tolerance.

**Stack:** NestJS · TypeScript · MongoDB · Redis · BullMQ · Socket.io · JWT/Passport ·
Angular · Angular Material · RxJS · Docker

## Status

**Phase 0 — Planning.** No application code yet. See `docs/` for the full design.

## Docs

| Doc | Contents |
|---|---|
| [`docs/requirements.md`](docs/requirements.md) | Functional & non-functional requirements, success criteria |
| [`docs/architecture.md`](docs/architecture.md) | Service breakdown, diagrams, data flow, fault-tolerance design |
| [`docs/database-design.md`](docs/database-design.md) | MongoDB collections, schemas, indexing strategy |
| [`docs/api-design.md`](docs/api-design.md) | REST API surface for `api-gateway` |
| [`docs/sequence-diagrams.md`](docs/sequence-diagrams.md) | Publish, execute, crash-recovery, and scheduling flows |
| [`docs/roadmap.md`](docs/roadmap.md) | Milestones, phases, working rules, definition of done |

## Repository Layout

```
distributed-workflow-engine/
  apps/
    api-gateway/       # Auth, Workflow/Node/Edge CRUD, Execution control API
    scheduler/         # Cron / delayed / recurring triggers
    worker/            # Executes node jobs pulled from BullMQ
    monitor/            # Aggregates events, streams to dashboard, audit logs
  frontend/
    angular-dashboard/ # Workflow builder + live monitoring UI
  packages/
    shared-types/      # Cross-service TypeScript types
    shared-utils/       # Cross-service utilities
    shared-events/      # Event contracts (pub/sub payloads)
    shared-dto/          # Shared DTOs / validation
    shared-config/       # Shared config module
  docker/               # Dockerfiles, docker-compose
  docs/                 # Planning & design docs (this Phase 0 deliverable set)
```

## Git Workflow

All commits go directly to `main` (no feature branches for this project). Commits follow
[Conventional Commits](https://www.conventionalcommits.org/):

```
feat(auth): add jwt authentication
feat(workflow): create workflow entity
fix(queue): resolve duplicate execution
refactor(api): simplify workflow service
test(worker): add heartbeat tests
docs(readme): update installation guide
```

## Development Rules

1. One feature at a time — never build multiple features together.
2. Every feature must compile before starting the next.
3. Every feature ships with: Service, Controller, Module, DTO, Schema, Repository, Tests.
4. No business logic inside controllers.
5. Dependency injection everywhere.
6. No direct MongoDB access inside controllers — use the Repository pattern.
7. Everything configurable belongs in `.env`.

## Next Step

Phase 1 — Project Setup: initialize the npm workspace, scaffold each NestJS app and the
Angular dashboard, wire up Docker Compose (MongoDB + Redis), Swagger, and a health-check
endpoint.
