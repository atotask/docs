---
title: Planning a cycle
lede: Managers and product managers draft the next cycle as a plan, check capacity, and submit it for review. This page walks through it.
---

> **Who can do this**
> Managers, product managers and admins. Developers can see plans but not change them.

## Before you start

Make sure the basics are in place. Admins do this once, then keep it current:

- **Members** are on the right teams. Managers add people to their team in **Admin → Teams**, and request a move when someone is on another team.
- **Initiatives** exist and have colours.
- **Sprints** are generated far enough ahead. Use **Admin → Sprints** to generate the next cycles.
- **Holidays** for each location are entered in **Admin → Holidays**.

## Draft the plan

{: .route}
1. Open **Admin → Plan Mode** and choose your team and the cycle. WIMR creates a draft plan if there is none.
2. **Rank initiatives.** Open the plan's settings menu (the gear) and choose **Initiatives**. Put them in priority order for this cycle. The ranking is shown to reviewers next to the plan.
3. **Allocate people.** Click a cell in the grid to give a person points on an initiative for a sprint. Drag people by their handle to change the order they are listed in.
4. **Add leave.** From the gear menu choose **Leaves & holidays** and enter planned leave for each person. If your team runs an on-call (DRI) rotation, set it under **DRI rotation**. Leave and holidays lower that person's capacity for the sprint.
5. **Ask other teams.** If you need someone from another team, raise an ask. Their manager sees it in their inbox and accepts or declines.
6. **Check readiness.** The readiness checklist lists anything that blocks the plan, such as a gap in the on-call (DRI) rotation, and links to where you fix it.
7. **Send to review.** Submit the plan. If blockers remain, WIMR asks you to confirm that you want to submit anyway.
8. **Lock it.** When the plan is agreed, lock it. A locked plan can be reopened as a draft if something changes.

## Change a plan later

Reopen a locked plan as a draft, make the change, and send it to review again. Each change is written to the audit log. To change many allocations at once, use the [API](/wimr/api/).

## Roll-up view

Leaders can open the roll-up for a cycle to see every team's plan side by side: points per initiative, open asks, and each team's summary.
