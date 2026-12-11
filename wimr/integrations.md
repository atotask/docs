---
title: Integrations
lede: WIMR connects to the tools where work and on-call duty are already tracked, so the timeline doesn't have to be typed in twice.
---

> **Who can do this**
> Admins, managers and product managers. Integration tokens are stored encrypted.

## Jira Cloud

- **Sync epics to initiatives.** Pick a Jira project and WIMR creates or updates an initiative for each epic.
- **Link issues to allocations.** Attach Jira issues to an allocation so the plan shows the actual work behind it.

To connect: open **Admin → Integrations → Jira Cloud**, enter your Jira site address, the email of the account to use, and a Jira API token, then save.

## Rootly

Sync on-call schedules from Rootly into a plan's on-call (DRI) rotation. WIMR reads who is on call each week and adds it to the plan, so on-call time is counted against capacity.

To connect: open **Admin → Integrations → Rootly**, paste a Rootly API token, then choose the schedule to sync.

## Something missing?

Email [hello@atotask.com](mailto:hello@atotask.com?subject=WIMR%20integration) and tell us which tool you'd like to connect.
