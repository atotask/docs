---
title: What Atotask Flow does
lede: Atotask Flow runs your processes as workflows. Each step calls a system, reshapes data, branches, loops, or waits for a person to decide.
---

## The problem it solves

Approvals, onboarding, sync jobs and other processes often live in scripts and inboxes. Nobody can see where a request is or why it stopped. In Flow you describe the process once as a workflow, and every run of it is recorded step by step.

## What you can do

- **Call any HTTP API**, with retries and timeouts.
- **Reshape data** between steps without writing code.
- **Branch** on a condition, such as the amount of a request.
- **Loop** over a list, one item at a time or several in parallel.
- **Run steps in parallel** and wait for all of them before moving on.
- **Pause for a person.** A run waits until someone approves, rejects or adds information, then carries on.
- **Get told when it ends.** Flow can call your system when a run completes or fails.

## How it fits together

A **workflow** is a JSON document: a list of steps (nodes) and the arrows between them (edges). You send it to Flow's API to start a **run**. Flow returns the run's status, and a resume token if the run is waiting for a person.

Read [Key ideas](/flow/concepts/) next, then build [your first workflow](/flow/first-workflow/).
