# API Design — api-gateway

All responses use the standard envelope:

```json
{
  "success": true,
  "message": "",
  "data": {},
  "timestamp": ""
}
```

Base path: `/api/v1`

## Auth
| Method | Path | Description |
|---|---|---|
| POST | `/auth/register` | Create user |
| POST | `/auth/login` | Returns access + refresh token |
| POST | `/auth/refresh` | Rotate access token |
| POST | `/auth/logout` | Invalidate refresh token |

## Workflows
| Method | Path | Description |
|---|---|---|
| GET | `/workflows` | List (filter by status/owner) |
| POST | `/workflows` | Create (draft) |
| GET | `/workflows/:id` | Get one |
| PATCH | `/workflows/:id` | Update draft |
| DELETE | `/workflows/:id` | Delete |
| POST | `/workflows/:id/clone` | Clone |
| POST | `/workflows/:id/publish` | Publish current draft → new immutable version |
| POST | `/workflows/:id/enable` | Enable |
| POST | `/workflows/:id/disable` | Disable |
| GET | `/workflows/:id/versions` | List versions |
| GET | `/workflows/:id/versions/:version` | Get specific version |
| POST | `/workflows/:id/versions/:version/rollback` | Rollback |

## Nodes & Edges (builder API, draft workflows only)
| Method | Path | Description |
|---|---|---|
| POST | `/workflows/:id/nodes` | Create node |
| PATCH | `/workflows/:id/nodes/:nodeId` | Update/move node |
| DELETE | `/workflows/:id/nodes/:nodeId` | Delete node |
| POST | `/workflows/:id/edges` | Connect nodes |
| DELETE | `/workflows/:id/edges/:edgeId` | Disconnect nodes |
| POST | `/workflows/:id/validate` | Validate graph (pre-publish) |

## Executions
| Method | Path | Description |
|---|---|---|
| POST | `/workflows/:id/executions` | Start execution (requires `Idempotency-Key` header) |
| GET | `/executions` | List (filter by workflow/status) |
| GET | `/executions/:id` | Get execution detail |
| POST | `/executions/:id/pause` | Pause |
| POST | `/executions/:id/resume` | Resume |
| POST | `/executions/:id/stop` | Stop |
| POST | `/executions/:id/cancel` | Cancel |
| POST | `/executions/:id/retry` | Retry from last failed node |
| GET | `/executions/:id/logs` | Execution log timeline |

## Workers
| Method | Path | Description |
|---|---|---|
| POST | `/workers/register` | Worker self-registration |
| POST | `/workers/:id/heartbeat` | Heartbeat + stats |
| GET | `/workers` | List worker status (dashboard) |

## Schedules
| Method | Path | Description |
|---|---|---|
| POST | `/workflows/:id/schedules` | Create cron/recurring/delayed trigger |
| GET | `/workflows/:id/schedules` | List |
| DELETE | `/schedules/:id` | Remove |

## Import / Export
| Method | Path | Description |
|---|---|---|
| GET | `/workflows/:id/export?format=json\|yaml\|zip` | Export |
| POST | `/workflows/import` | Import + validate |

## Monitoring
| Method | Path | Description |
|---|---|---|
| GET | `/analytics/overview` | Success rate, avg runtime, worker utilization |
| GET | `/audit-logs` | Filterable audit trail |
| WS | `/ws/executions` | Live execution/queue/worker events (Socket.io namespace) |

## Conventions
- All list endpoints support `?page=&limit=&sort=`.
- All mutating endpoints on non-draft workflows return `409 Conflict`.
- `Idempotency-Key` is mandatory on `POST /executions` — duplicate keys return the existing
  execution instead of creating a new one.
- Every endpoint is documented in Swagger (`/api/docs`), generated from DTOs — no
  hand-maintained API docs drift.
