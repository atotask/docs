---
title: Users and sign-in
lede: Who can sign in, how, and what each role is allowed to do.
---

## Roles

Every user has one role. Admins set it in **Admin → Users**.

| Can... | Viewer | Developer | Product manager | Manager | Admin |
|---|:-:|:-:|:-:|:-:|:-:|
| See the timeline and the Delivery Tracker | ✓ | ✓ | ✓ | ✓ | ✓ |
| Export to Excel and PDF | ✓ | ✓ | ✓ | ✓ | ✓ |
| Create and edit initiatives | | | ✓ | ✓ | ✓ |
| Draft, review and lock plans, allocations and asks | | | ✓ | ✓ | ✓ |
| Set up Jira and Rootly | | | ✓ | ✓ | ✓ |
| Read and download the audit log | | | ✓ | ✓ | ✓ |
| Add people to a team, request and accept moves | | | | ✓ | ✓ |
| Create personal access tokens | | | | ✓ | ✓ |
| Create users, change roles, set up sign-in | | | | | ✓ |
| Create and delete teams | | | | | ✓ |

## Sign-in options

- **Email and password.** Admins create users in **Admin → Users**. Repeated failed sign-ins are slowed down.
- **Microsoft sign-in.** Admins can connect your Microsoft Entra ID tenant in **Admin → Security → Identity Providers**, so people use their work account.

A session lasts up to 24 hours, then the user signs in again.

## Personal access tokens

Managers and admins can create a personal access token for scripts and other tools to use instead of a password. Create one in **Admin → Security → Access Tokens**. A token:

- starts with `wimr_` and is shown only once, when you create it;
- acts as you, with your role;
- can be revoked at any time, and shows when it was last used.

See [API](/wimr/api/) for how to use one.
