# Requirements — Distributed Workflow Engine

## 1. Purpose

Build a production-grade workflow orchestration engine (in the spirit of Temporal, Netflix
Conductor, Camunda, AWS Step Functions) to demonstrate mastery of distributed systems,
microservices, queue processing, event-driven architecture, scheduling, retry logic, and
fault tolerance — using NestJS, Angular, MongoDB, Redis, and BullMQ.

## 2. Functional Requirements

### 2.1 Auth & Access
- FR-1: Users can register, log in, and receive a JWT access token + refresh token.
- FR-2: Roles: Admin, Developer, Operator. Each role has distinct permissions.
- FR-3: All protected routes are guarded by JWT + RBAC guards.

### 2.2 Workflow Management
- FR-4: A user can create, read, update, delete, clone, and version a workflow.
- FR-5: Workflows have a lifecycle: Draft → Published → Enabled/Disabled.
- FR-6: Workflow versions are immutable once published; edits create a new version.

### 2.3 Node System
- FR-7: A workflow is a graph of nodes (Start, Task, Decision, Delay, Parallel, Merge,
  Webhook, API, Email, End) connected by edges.
- FR-8: Nodes can be created, updated, moved, deleted, connected, and disconnected via API.
- FR-9: A workflow can be validated (no orphan nodes, exactly one Start, reachable End, etc.)
  before publishing.

### 2.4 Execution Engine
- FR-10: A published workflow can be started, paused, resumed, stopped, cancelled, or retried.
- FR-11: Execution proceeds node-by-node, persisting state after each node completes.
- FR-12: Execution state is recoverable after an engine or worker crash (checkpointing).

### 2.5 Queueing & Workers
- FR-13: Node execution is dispatched as BullMQ jobs (priority, delayed, retry, dead-letter
  queues).
- FR-14: Workers register themselves, send heartbeats, and report capabilities/capacity.
- FR-15: Jobs are only assigned to workers with matching capabilities and available capacity.

### 2.6 Scheduling & Retries
- FR-16: Workflows can be triggered by cron schedule, delay, or recurring interval.
- FR-17: Failed nodes retry per a configurable policy (linear, exponential, fixed, custom)
  with circuit-breaker protection against cascading failure.

### 2.7 Monitoring & Observability
- FR-18: A dashboard shows live executions, worker health, queue depth, and logs.
- FR-19: Real-time updates are pushed via Socket.io (execution/worker/queue events).
- FR-20: All actions (login, execution, retry, config change) are audit-logged.

### 2.8 Notifications & Import/Export
- FR-21: Workflow outcomes can trigger Email/Webhook/Slack/Teams/Discord notifications.
- FR-22: Workflows can be imported/exported as JSON/YAML/ZIP with validation on import.

## 3. Non-Functional Requirements

- NFR-1 (Reliability): No job is lost on a single worker or engine-node crash.
- NFR-2 (Idempotency): Re-delivered jobs never double-execute a node's side effects.
- NFR-3 (Scalability): Multiple worker instances can run concurrently against the same queue.
- NFR-4 (Security): Helmet, CORS, rate limiting, and input validation on every public endpoint.
- NFR-5 (Observability): Structured logs with correlation/request IDs on every request.
- NFR-6 (Config): No secrets or environment-specific values hardcoded — all via `.env`.
- NFR-7 (Testability): Every service has unit tests; every API has integration tests.

## 4. Out of Scope (v1)

- Multi-tenant billing / usage metering
- Visual workflow marketplace / templates store
- Non-Socket.io transport (gRPC streaming, SSE) — may revisit later
- Kubernetes-native operator (Docker Compose only for v1)

## 5. Success Criteria

A workflow with parallel branches, a delayed node, and a retry-prone webhook node can be:
1. Authored via API, validated, and published.
2. Triggered manually and on a cron schedule.
3. Executed across 2+ worker instances concurrently.
4. Survives a worker being killed mid-execution (job recovers on another worker).
5. Observed end-to-end on the Angular dashboard in real time.
