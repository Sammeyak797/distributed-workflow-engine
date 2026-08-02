# Architecture — Distributed Workflow Engine

## 1. High-Level Overview

The system is a set of independently deployable NestJS services communicating over
Redis-backed queues (BullMQ) and MongoDB, fronted by a single API Gateway and observed
through an Angular dashboard connected via Socket.io.

```mermaid
flowchart TB
    subgraph Client
        UI[Angular Dashboard]
    end

    subgraph Gateway
        GW[API Gateway<br/>NestJS]
    end

    subgraph Core Services
        SCH[Scheduler Service]
        WRK[Worker Service - N instances]
        MON[Monitor Service]
    end

    subgraph Infra
        MDB[(MongoDB)]
        RDS[(Redis)]
        BMQ[[BullMQ Queues]]
    end

    UI -- REST + WebSocket --> GW
    GW -- reads/writes --> MDB
    GW -- enqueues jobs --> BMQ
    SCH -- cron triggers --> BMQ
    BMQ -- backed by --> RDS
    WRK -- consumes jobs --> BMQ
    WRK -- heartbeat/state --> MDB
    WRK -- execution events --> RDS
    MON -- subscribes --> RDS
    MON -- pushes live updates --> UI
    GW -- pushes live updates --> UI
```

## 2. Services

| Service | Responsibility |
|---|---|
| **api-gateway** | Auth, Workflow CRUD, Node/Edge CRUD, Execution control API, public REST surface, Swagger docs |
| **scheduler** | Cron/delayed/recurring triggers; enqueues workflow-start jobs into BullMQ |
| **worker** | Pulls node-execution jobs from BullMQ, executes node logic, reports heartbeat/capacity, writes execution state |
| **monitor** | Aggregates execution/queue/worker events, streams to dashboard over Socket.io, writes audit logs |

Each service is its own NestJS app under `apps/`, sharing code via `packages/` (shared
types, DTOs, event contracts, utils, config).

## 3. Why Separate Services (not a monolith)

- **Independent scaling**: worker instances scale horizontally with load; the gateway does not.
- **Fault isolation**: a crashing worker never takes down the API or scheduler.
- **Matches real orchestrators**: Temporal/Conductor separate control plane (gateway/scheduler)
  from execution plane (workers) for exactly this reason.

## 4. Data Flow (Execution Path)

1. Gateway or Scheduler enqueues a `workflow.start` job.
2. Engine logic (in worker or a dedicated execution coordinator — decided in Phase 6) resolves
   the next node(s) to run and enqueues `node.execute` jobs.
3. A worker instance picks up `node.execute`, executes it, persists node result + state
   checkpoint to MongoDB, and enqueues the next node(s) or marks execution complete/failed.
4. Every state transition emits an event on Redis pub/sub, consumed by the Monitor service
   and pushed to the Angular dashboard over Socket.io.

## 5. Fault Tolerance Building Blocks

- **Leases/locks** on in-progress nodes so two workers can't execute the same node twice.
- **Idempotency keys** on job payloads so BullMQ's at-least-once delivery is safe.
- **Checkpointing** after every node so execution resumes mid-graph, not from the start.
- **Dead-letter queue** for jobs that exhaust retries, surfaced on the dashboard for
  manual intervention.

## 6. Cross-Cutting Concerns (all services)

- Global exception filter → consistent `{ success, message, data, timestamp }` envelope
- Request ID / correlation ID propagation (HTTP header → job payload → logs)
- Centralized `ConfigModule` reading from `.env`, validated at boot
- Structured (JSON) logging

## 7. Deployment (v1)

Docker Compose brings up: `mongodb`, `redis`, `api-gateway`, `scheduler`, `worker` (scaled to
2+ replicas), `monitor`, and the Angular dashboard behind nginx. Kubernetes is an explicit
non-goal for v1 (see requirements.md §4).
