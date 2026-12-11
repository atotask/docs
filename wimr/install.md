---
title: Install WIMR on your servers
lede: Run Where Is My Resource inside your own network. Your data stays in your PostgreSQL database.
---

> **Early access**
> Email [hello@atotask.com](mailto:hello@atotask.com?subject=WIMR%20on-premise) for the install package. It contains the container images and a Docker Compose file.

## What you need

- A Linux server that can run containers. The install package includes sizing advice for your number of users.
- Docker with Docker Compose, or Node.js 18 or later
- PostgreSQL 14 or later. The Compose file includes one; use your own for production.
- A hostname and TLS certificate, for example `wimr.yourcompany.com`

## Install

{: .route}
1. Unpack the install package on the server.
2. Copy `server/.env.example` to `.env` and fill in the settings below. Change every password and secret.
3. Start it:
   ```bash
   docker compose up -d
   ```
   On first start WIMR creates its database tables and the first admin user.
4. Put your reverse proxy (nginx, a load balancer, IIS) in front, serving HTTPS on your hostname.
5. Open the site and sign in as the admin. Then create teams and users, as described in [Planning a cycle](/wimr/planning/).

## Settings

| Setting | What it is |
|---|---|
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | Your PostgreSQL connection |
| `PORT` | Port the server listens on. Default `3001` |
| `NODE_ENV` | Set to `production` |
| `SESSION_SECRET` | A long random string that signs sign-in cookies |
| `DEFAULT_ORG_SLUG`, `DEFAULT_ORG_NAME` | Your organisation's short name (used in URLs) and display name |
| `ADMIN_EMAIL`, `ADMIN_USERNAME`, `ADMIN_PASSWORD` | The first admin user, created on first start |
| `INTEGRATION_ENCRYPTION_KEY` | 64 hex characters. Encrypts Jira, Rootly and sign-in secrets. Generate with `openssl rand -hex 32` |
| `CLIENT_URL`, `SERVER_URL` | The public address of the site. In production both are your hostname |
| `ALLOWED_ORIGIN` | Your public address, for example `https://wimr.yourcompany.com` |
| `AZURE_KEYVAULT_URL` | Optional. Read the encryption key from Azure Key Vault instead |

## Upgrade

{: .route}
1. Back up the database.
2. Unpack the new package over the old one, keeping your `.env`.
3. Run `docker compose up -d`. Database changes are applied on start.

## Check it's running

`GET /api/health` returns `200` when the server and database are up. Point your monitoring at it.
