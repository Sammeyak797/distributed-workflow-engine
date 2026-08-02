# Database Design — MongoDB

## 1. Collections Overview

```
users
workflows
workflow_versions
nodes
edges
executions
execution_logs
workers
queues
audit_logs
notifications
settings
```

## 2. Schemas

### users
```ts
{
  _id: ObjectId,
  email: string,          // unique
  passwordHash: string,
  role: 'admin' | 'developer' | 'operator',
  refreshTokenHash: string | null,
  createdAt: Date,
  updatedAt: Date
}
```

### workflows
```ts
{
  _id: ObjectId,
  name: string,
  description: string,
  status: 'draft' | 'published' | 'disabled',
  currentVersion: number,       // points to latest workflow_versions.version
  ownerId: ObjectId,            // -> users
  createdAt: Date,
  updatedAt: Date
}
```

### workflow_versions
```ts
{
  _id: ObjectId,
  workflowId: ObjectId,   // -> workflows
  version: number,
  nodeIds: ObjectId[],    // -> nodes (snapshot for this version)
  edgeIds: ObjectId[],    // -> edges (snapshot for this version)
  isImmutable: true,
  publishedAt: Date | null,
  createdAt: Date
}
```

### nodes
```ts
{
  _id: ObjectId,
  workflowId: ObjectId,
  type: 'start'|'task'|'decision'|'delay'|'parallel'|'merge'|'webhook'|'api'|'email'|'end',
  name: string,
  position: { x: number, y: number },
  inputs: Record<string, unknown>,
  outputs: Record<string, unknown>,
  configuration: Record<string, unknown>,   // e.g. retry policy, URL, template
  createdAt: Date,
  updatedAt: Date
}
```

### edges
```ts
{
  _id: ObjectId,
  workflowId: ObjectId,
  sourceNodeId: ObjectId,
  targetNodeId: ObjectId,
  condition: string | null   // for decision-node branches
}
```

### executions
```ts
{
  _id: ObjectId,
  workflowId: ObjectId,
  versionNumber: number,
  status: 'pending'|'running'|'paused'|'completed'|'failed'|'cancelled',
  currentNodeIds: ObjectId[],     // supports parallel branches
  context: Record<string, unknown>, // execution-scoped variables
  startedAt: Date,
  finishedAt: Date | null,
  triggeredBy: 'manual' | 'schedule' | 'webhook',
  idempotencyKey: string          // unique, prevents duplicate start
}
```

### execution_logs
```ts
{
  _id: ObjectId,
  executionId: ObjectId,
  nodeId: ObjectId | null,
  level: 'info'|'warn'|'error',
  message: string,
  metadata: Record<string, unknown>,
  timestamp: Date
}
```

### workers
```ts
{
  _id: ObjectId,
  workerId: string,          // stable identity across restarts
  hostname: string,
  capabilities: string[],    // node types this worker can execute
  concurrency: number,
  status: 'online'|'offline'|'draining',
  lastHeartbeatAt: Date,
  cpuUsage: number,
  memoryUsage: number,
  runningJobCount: number,
  version: string
}
```

### queues
Denormalized/derived from BullMQ + Redis for dashboard display (not the source of truth —
Redis is). Optionally cached snapshots for historical queue-depth charts.

### audit_logs
```ts
{
  _id: ObjectId,
  userId: ObjectId | null,
  action: string,             // e.g. 'workflow.publish', 'execution.retry'
  entityType: string,
  entityId: ObjectId,
  metadata: Record<string, unknown>,
  ip: string,
  timestamp: Date
}
```

### notifications
```ts
{
  _id: ObjectId,
  executionId: ObjectId,
  channel: 'email'|'webhook'|'slack'|'teams'|'discord',
  target: string,
  status: 'pending'|'sent'|'failed',
  sentAt: Date | null
}
```

### settings
```ts
{
  _id: ObjectId,
  key: string,     // unique
  value: unknown,
  updatedAt: Date
}
```

## 3. Indexing Strategy

| Collection | Index | Reason |
|---|---|---|
| users | `{ email: 1 }` unique | login lookup |
| workflows | `{ ownerId: 1, status: 1 }` | dashboard listing/filtering |
| workflow_versions | `{ workflowId: 1, version: 1 }` unique | version lookup |
| nodes / edges | `{ workflowId: 1 }` | fetch graph by workflow |
| executions | `{ workflowId: 1, status: 1 }`, `{ idempotencyKey: 1 }` unique | status queries, dedupe |
| execution_logs | `{ executionId: 1, timestamp: 1 }` | timeline queries |
| workers | `{ workerId: 1 }` unique, `{ status: 1 }` | health queries |
| audit_logs | `{ entityType: 1, entityId: 1, timestamp: -1 }` | audit trail per entity |

## 4. Design Notes

- **Snapshot versioning**: `workflow_versions` stores references, not copies, of nodes/edges
  at publish time — nodes/edges are only mutated while a workflow is in `draft`.
- **Idempotency**: enforced at the DB layer via a unique index on `executions.idempotencyKey`,
  not just application logic — this is the actual dedupe guarantee under concurrent enqueues.
- **No relational joins**: all cross-references are `ObjectId` and resolved application-side;
  this is intentional (matches MongoDB's document-model strengths, avoids `$lookup` on hot paths).
