---
title: Key ideas
lede: Workflows, nodes, edges, context and runs. Once these are clear, the rest of Flow follows.
---
{% raw %}

## Workflow

A workflow is a JSON document that describes a process:

```json
{
  "id": "expense-approval",
  "name": "Expense approval",
  "version": "1.0.0",
  "onSystemFailure": "fail",
  "executionTimeoutMs": 600000,
  "callbackUrl": "https://example.com/hooks/flow",
  "nodes": [ ... ],
  "edges": [ ... ]
}
```

| Field | Meaning |
|---|---|
| `id`, `name`, `version` | How you identify the workflow |
| `onSystemFailure` | What happens when a node fails. `fail` stops the run; `resume` carries on with the other steps. A node's own `onFailure` setting overrides this |
| `executionTimeoutMs` | Longest a run may take. Default 10 minutes |
| `callbackUrl` | Optional. Flow sends a POST here when a run ends |
| `nodes`, `edges` | The steps and how they connect |

## Nodes

A node is one step. Every workflow has exactly one `start` node, which is where runs begin. The other types are `http`, `transform`, `condition`, `loop` and `wait_for_human`. See the [Node reference](/flow/nodes/).

## Edges

An edge is an arrow from one node to another: `{"id": "e1", "source": "start", "target": "fetch"}`.

- **Parallel.** When a node has several outgoing edges, their targets run at the same time.
- **Join.** When a node has several incoming edges, it waits for all of them.
- **Branch.** Edges leaving a `condition` node carry a `condition`; the first true one is followed. Mark one edge `"isDefault": true` for when none match.
- **Loop.** Edges leaving a `loop` node are marked `"edgeType": "loop_body"` (run for each item) or `"edgeType": "loop_exit"` (run after the last item).

Flow checks the graph before running it: one start node, every node reachable, no cycles, a default branch on each condition and both edge types on each loop.

## Context and templates

Every run has a **context**: the input you start it with, plus each node's output stored under the node's `id`. Use `{{...}}` to read from it anywhere in a node's settings:

| Template | Reads |
|---|---|
| `{{amount}}` or `{{input.amount}}` | `amount` from the input |
| `{{fetch_user.body.email}}` | The `email` field of the response body of node `fetch_user` |
| `{{approve.resumeData.approved}}` | What the person sent when they resumed node `approve` |
| `{{item}}`, `{{index}}` | The current item and its position, inside a loop |

In a `transform`, a string that is only a template, such as `"{{fetch_user.body}}"`, keeps the value's type (an object stays an object). Everywhere else, values are inserted as text.

Conditions on edges use the same names without needing the braces: `amount >= 10000 && input.urgent == true`. They support `== != < > <= >=`, `&& || !`, `+ - * / %` and brackets. They cannot call functions, so a workflow can't run arbitrary code.

## Runs

Each time you start a workflow you get a **run** (an execution) with an `id` and a status:

| Status | Meaning |
|---|---|
| `running` | Steps are in progress |
| `paused` | Waiting for a person; has a `resumeToken` |
| `completed` | Finished successfully |
| `failed` | A step failed, or the run timed out |
| `terminated` | Stopped on request |

Each node in a run records its own status, attempts, input, output and any error, so you can see exactly where a run is and why.
{% endraw %}
