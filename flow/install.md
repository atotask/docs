---
title: Install Flow on your servers
lede: Run Atotask Flow inside your own network, next to the systems it calls.
---

> **Early access**
> Email [hello@atotask.com](mailto:hello@atotask.com?subject=Flow%20on-premise) for the install package. It contains the container image and a Docker Compose file.

> **Keep Flow private**
> On your own servers, Flow's API doesn't check who is calling. Run it on a private network, or put it behind your API gateway or reverse proxy and require sign-in there.
{: .warn}

## What you need

- A Linux server that can run containers
- Docker with Docker Compose
- PostgreSQL 15 or later. The Compose file includes one; use your own for production.

## Install

{: .route}
1. Unpack the install package on the server.
2. Set the settings below in the Compose file or an `.env` file. Change every password.
3. Start it:
   ```bash
   docker compose up -d
   ```
4. Check `GET /health` returns `200`, then start your [first workflow](/flow/first-workflow/).

## Settings

| Setting | What it is |
|---|---|
| `PORT` | Port Flow listens on. Default `3000` |
| `DB_PROVIDER` | `postgres` to keep runs in PostgreSQL. `memory` keeps them only until restart; use it for trying Flow out |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | Your PostgreSQL connection |
| `DB_POOL_MIN`, `DB_POOL_MAX` | Optional database connection pool size |
| `NODE_ENV` | Set to `production` |

## Upgrade

{: .route}
1. Back up the database.
2. Load the new image from the package.
3. Run `docker compose up -d`.
