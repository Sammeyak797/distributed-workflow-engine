# Sequence Diagrams

## 1. Publish a Workflow

```mermaid
sequenceDiagram
    participant U as User (Angular)
    participant GW as API Gateway
    participant DB as MongoDB

    U->>GW: POST /workflows/:id/validate
    GW->>DB: fetch nodes + edges
    GW-->>U: 200 validation result

    U->>GW: POST /workflows/:id/publish
    GW->>DB: fetch draft nodes + edges
    GW->>DB: create workflow_versions (immutable snapshot)
    GW->>DB: update workflows.status = published
    GW-->>U: 200 { version }
```

## 2. Start & Execute a Workflow

```mermaid
sequenceDiagram
    participant U as User / Scheduler
    participant GW as API Gateway
    participant Q as BullMQ / Redis
    participant W as Worker
    participant DB as MongoDB
    participant M as Monitor

    U->>GW: POST /workflows/:id/executions (Idempotency-Key)
    GW->>DB: check idempotencyKey unique index
    GW->>DB: create execution (status=pending)
    GW->>Q: enqueue node.execute (Start node)
    GW-->>U: 202 { executionId }

    Q->>W: deliver job
    W->>DB: acquire lease on node
    W->>W: execute node logic
    W->>DB: checkpoint execution.context + status
    W->>Q: enqueue next node job(s)
    W->>Q: publish execution.progress event (Redis pub/sub)
    Q-->>M: event
    M-->>U: WS push (live update)

    Note over W,Q: repeats node-by-node until End node
    W->>DB: update execution.status = completed
    W->>Q: publish execution.completed event
```

## 3. Worker Crash Recovery

```mermaid
sequenceDiagram
    participant W1 as Worker A
    participant Q as BullMQ / Redis
    participant DB as MongoDB
    participant W2 as Worker B

    W1->>DB: acquire lease on node (TTL)
    W1--xW1: crashes mid-execution
    Note over DB: lease TTL expires (no heartbeat renewal)
    Q->>Q: job visibility timeout elapses, job re-queued

    W2->>Q: poll for jobs
    Q-->>W2: deliver same node.execute job
    W2->>DB: check idempotency / last checkpoint
    W2->>DB: acquire new lease
    W2->>W2: resume from last checkpoint (not from scratch)
    W2->>DB: update execution state
```

## 4. Scheduled Trigger

```mermaid
sequenceDiagram
    participant S as Scheduler Service
    participant DB as MongoDB
    participant Q as BullMQ / Redis
    participant GW as API Gateway

    loop every tick
        S->>DB: find due schedules (cron/recurring/delayed)
        S->>DB: check workflow.status == published
        S->>GW: internal call: start execution (idempotencyKey = scheduleId+timestamp)
        GW->>Q: enqueue node.execute (Start node)
        S->>DB: update schedule.nextRunAt
    end
```
