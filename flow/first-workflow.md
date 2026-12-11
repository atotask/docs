---
title: Your first workflow
lede: Build an expense approval. Small amounts are approved automatically; larger ones wait for a manager.
---
{% raw %}

## What it does

```
start → check amount ─┬─ under 1,000 ─→ auto approve ─────────────┐
                      └─ otherwise ───→ ask manager → record ─────┴→ (end)
```

## 1. Write the workflow

Save this as `expense.json`:

```json
{
  "id": "expense-approval",
  "name": "Expense approval",
  "version": "1.0.0",
  "onSystemFailure": "fail",
  "nodes": [
    { "id": "start", "name": "Start", "type": "start" },
    { "id": "check", "name": "Check amount", "type": "condition", "config": {} },
    { "id": "auto", "name": "Auto approve", "type": "transform",
      "config": { "expression": "{\"approved\": true, \"by\": \"system\"}" } },
    { "id": "ask", "name": "Ask manager", "type": "wait_for_human",
      "config": { "timeoutMs": 86400000, "message": "Approve this expense?" } },
    { "id": "record", "name": "Record decision", "type": "transform",
      "config": { "expression": "{\"approved\": \"{{ask.resumeData.approved}}\", \"by\": \"{{ask.resumeData.by}}\"}" } }
  ],
  "edges": [
    { "id": "e1", "source": "start", "target": "check" },
    { "id": "e2", "source": "check", "target": "auto", "condition": "{{amount}} < 1000", "label": "under 1,000" },
    { "id": "e3", "source": "check", "target": "ask", "isDefault": true, "label": "otherwise" },
    { "id": "e4", "source": "ask", "target": "record" }
  ]
}
```

## 2. Start a run

Send the workflow and the input together:

```bash
jq -n --slurpfile wf expense.json '{workflow: $wf[0], context: {amount: 4200, employee: "Asha"}}' \
| curl -s -X POST https://YOUR-FLOW-HOST/workflows/execute \
    -H "Content-Type: application/json" -d @-
```

The amount is over 1,000, so the run pauses at **Ask manager** and Flow answers `202`:

```json
{
  "message": "Workflow paused, waiting for human action",
  "execution": {
    "id": "3f1c…",
    "status": "paused",
    "resumeToken": "9b2e…",
    "pauseTimeoutAt": "2026-12-13T10:00:00.000Z",
    "currentNodeIds": ["ask"]
  }
}
```

Send the `resumeToken` to whoever decides: in an email, a chat message or your own app.

## 3. Resume it

When the manager decides, send their answer with the token:

```bash
curl -s -X POST https://YOUR-FLOW-HOST/workflows/resume \
  -H "Content-Type: application/json" \
  -d '{"resumeToken": "9b2e…", "data": {"approved": true, "by": "Rohan"}}'
```

The run continues to **Record decision** and completes. The response has `"status": "completed"` and the full context, including `record`.

If someone tries to resume after `pauseTimeoutAt`, the run is marked failed with the error `Wait for human timed out`.

## 4. Check on a run

```bash
curl -s https://YOUR-FLOW-HOST/workflows/executions/3f1c…
```

Start another run with `"amount": 300` and it completes straight away through **Auto approve**.

## Next

Add an `http` node after **Record decision** to post the result to your expenses system. See the [Node reference](/flow/nodes/).
{% endraw %}
