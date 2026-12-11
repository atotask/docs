---
title: Node reference
lede: Every node type, its settings, and what it adds to the context.
---
{% raw %}

All nodes have an `id` (unique in the workflow; other nodes read its output by this name), a `name` shown in run history, and a `type`. Any node except `start` can set `"onFailure": "continue"` so that its failure doesn't stop the run.

## start

Where every run begins. Exactly one per workflow, with no settings.

```json
{ "id": "start", "name": "Start", "type": "start" }
```

## http

Calls an HTTP API.

| Setting | Required | Meaning |
|---|:-:|---|
| `url` | ✓ | Address to call. Templates allowed |
| `method` | ✓ | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| `headers` | | Object of header names and values. Templates allowed |
| `body` | | Request body, sent as JSON. Templates allowed |
| `timeoutMs` | | How long to wait for an answer |
| `retry` | | `{ "maxAttempts": 3, "backoffMs": 1000, "backoffMultiplier": 2, "maxBackoffMs": 10000 }` |

**Output:** `{ "status": 200, "headers": { ... }, "body": ... }`. A JSON response body is parsed; anything else is kept as text. A `4xx` or `5xx` answer counts as a failure and is retried if `retry` is set.

```json
{ "id": "fetch_user", "name": "Fetch user", "type": "http",
  "config": { "url": "https://api.example.com/users/{{input.userId}}", "method": "GET",
              "timeoutMs": 5000, "retry": { "maxAttempts": 3, "backoffMs": 1000, "backoffMultiplier": 2 } } }
```

## transform

Builds a new object from the context. No code, only a JSON mapping.

| Setting | Required | Meaning |
|---|:-:|---|
| `expression` | ✓ | A JSON object, written as a string. Values can be templates |

**Output:** the object.

```json
{ "id": "summary", "name": "Summarise", "type": "transform",
  "config": { "expression": "{\"email\": \"{{fetch_user.body.email}}\", \"total\": \"{{input.amount}}\"}" } }
```

## condition

Chooses one path. The node has no settings; the choices are on its outgoing edges.

```json
{ "id": "check", "name": "Check amount", "type": "condition", "config": {} }
```

```json
{ "id": "big",   "source": "check", "target": "director", "condition": "amount >= 10000" },
{ "id": "mid",   "source": "check", "target": "manager",  "condition": "amount >= 1000" },
{ "id": "small", "source": "check", "target": "auto",     "isDefault": true }
```

Edges are tried in order; the first true one is followed. Exactly one edge must be the default.

## loop

Runs part of the graph once for each item in a list.

| Setting | Required | Meaning |
|---|:-:|---|
| `items` | ✓ | The list, for example `"{{fetch_users.body}}"` |
| `itemVar` | | Name of the current item. Default `item` |
| `indexVar` | | Name of the current position. Default `index` |
| `maxConcurrency` | | How many items run at once. Default `1`, one after another |
| `continueOnError` | | `true` to keep going when one item fails. Default `false` |

Mark the edge into the repeated steps `"edgeType": "loop_body"`, and the edge to what comes after `"edgeType": "loop_exit"`. Each item runs with its own copy of the context, so variables set for one item don't leak into the next. Loops can be nested.

## wait_for_human

Pauses the run until a person responds.

| Setting | Required | Meaning |
|---|:-:|---|
| `timeoutMs` | ✓ | How long to wait. After this the run can no longer be resumed |
| `message` | | Text to show the person |

The run's status becomes `paused` and you get a `resumeToken`. Resume it with [`POST /workflows/resume`](/flow/api/#resume-a-run).

**Output, after resuming:** `{ "resumedAt": "…", "resumeData": { …what was sent… } }`.
{% endraw %}
