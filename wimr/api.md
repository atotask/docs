---
title: API
lede: Everything you can see in WIMR you can also read over a REST API, and anything a manager can change can be changed from a script.
---

## Authenticate

Create a personal access token in **Admin → Security → Access Tokens** (managers and admins). Send it as a bearer token:

```bash
curl https://YOUR-WIMR-HOST/api/orgs/YOUR-ORG/auth/whoami \
  -H "Authorization: Bearer wimr_your_token_here"
```

The token acts as you, with your role. Keep it secret, and revoke it in the same screen when you no longer need it. Requests with a missing, revoked or malformed token get `401 Invalid API key`.

## Base URL

Every endpoint lives under your organisation:

```
https://YOUR-WIMR-HOST/api/orgs/YOUR-ORG/
```

`YOUR-ORG` is the short name in your browser's address bar after you sign in, for example `/orgs/acme/`.

## Read endpoints

Available to every role.

| Method | Path | Returns |
|---|---|---|
| GET | `/auth/whoami` | The signed-in user and role |
| GET | `/teams` | Teams, with parent teams |
| GET | `/teams/{id}/members` | Members of a team |
| GET | `/teams/{id}/initiatives` | Initiatives of a team |
| GET | `/sprints?from=&to=` | Sprints in a range |
| GET | `/sprints/current` | The sprint running today |
| GET | `/allocations` | Allocations; filter with `team_id`, `sub_team_id`, `initiative_id`, `member_id`, `sprint_from`, `sprint_to` |
| GET | `/allocations/by-team` | Allocations grouped by team |
| GET | `/allocations/by-initiative` | Allocations grouped by initiative |
| GET | `/export/xlsx` | The timeline as Excel |
| GET | `/export/pdf` | The timeline as PDF |

## Change endpoints

Paths under `/admin/` change data and follow the role rules in [Users and sign-in](/wimr/users/). The main groups:

| Path | Manages |
|---|---|
| `/admin/initiatives` | Initiatives |
| `/admin/members` | Members and team membership |
| `/admin/plans` | Plans, their allocations and status |
| `/admin/plans/{planId}/asks` | Asks to other teams |
| `/admin/holidays` | Holidays |
| `/admin/cycles` | Cycles |
| `/admin/audit-logs` | The audit log (read only) |

Every change made through the API is written to the audit log under your name.

## Example: who is on an initiative this sprint

```bash
HOST=https://YOUR-WIMR-HOST/api/orgs/YOUR-ORG
AUTH="Authorization: Bearer $WIMR_TOKEN"

SPRINT=$(curl -s "$HOST/sprints/current" -H "$AUTH" | jq .id)
curl -s "$HOST/allocations?initiative_id=12&sprint_from=$SPRINT&sprint_to=$SPRINT" -H "$AUTH"
```

## Errors

Errors come back as JSON with an `error` field and a matching HTTP status: `400` for bad input, `401` for a bad token, `403` when your role can't do this, `404` when the item doesn't exist in your organisation.
