---
title: API
lede: Start, resume, check and stop runs over HTTP. All requests and answers are JSON.
---

Replace `YOUR-FLOW-HOST` with your Flow address. On the cloud service it comes with your account; on your own servers it is where you [installed Flow](/flow/install/).

## Start a run

`POST /workflows/execute`

```json
{ "workflow": { ...workflow definition... }, "context": { "amount": 4200 } }
```

Flow checks the workflow first and answers `400` with a `message` if something is wrong, for example a missing start node or a node nobody can reach.

| Answer | When |
|---|---|
| `200`, `status: completed` | The run finished. `execution.context` has every node's output |
| `200`, `status: failed` | A step failed. `execution.error` says which and why |
| `202`, `status: paused` | Waiting for a person. Keep `execution.resumeToken` |
| `202`, `status: running` | Still going. Check it with the run's `id` |

## Resume a run

`POST /workflows/resume`

```json
{ "resumeToken": "9b2e…", "data": { "approved": true, "by": "Rohan" } }
```

`data` becomes the waiting node's `resumeData`. The answer has the run's new status, which may be `paused` again if it reaches another wait.

## Check a run

`GET /workflows/executions/{id}`

Returns the run, its status, and each node's status, attempts, output and error.

## Stop a run

`POST /workflows/executions/{id}/terminate`

Stops a running or paused run. Its status becomes `terminated`.

## Be told when a run ends

Set `callbackUrl` on the workflow. When a run completes, fails or is terminated, Flow sends:

```json
POST {callbackUrl}
{ "executionId": "3f1c…", "workflowId": "expense-approval", "status": "completed",
  "context": { ... }, "error": null, "completedAt": "2026-12-12T10:04:11.000Z" }
```

## Health check

`GET /health` returns `200` when Flow is up.
