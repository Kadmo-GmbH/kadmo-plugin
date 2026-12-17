---
name: kadmo-start
description: Names the Kadmo account and role a session is bound to, reads the account's setup and picks the Kadmo skill that fits the request. Applies when a request names Kadmo and no other Kadmo skill fits it, when it is not clear which Kadmo account is connected, or when someone asks how Kadmo works, how work can be started, what Kadmo's plans and prices are or which plan the account is on.
---

# Start with Kadmo

This skill uses the `kadmo` MCP server's tools. Kadmo runs AI agents on a team's tickets; this skill names the account the session acts for and picks the skill that does the work.

## 1. Name the account

Call `whoami` before anything else. It names the person, the account, the role (admin or user) and the client this session is bound to. One machine can hold several Kadmo accounts, each with a sign-in of its own, so:

- Say which account the session acts for before any start or write, in the same answer that asks the person to confirm.
- If the person names another account than the one `whoami` answers, stop: say which account is connected and which one they named, and change nothing.
- A user has no admin-only tool. When a request needs one, say that an admin of the account makes that change, and stop.

## 2. Read the account's setup

Call `whoami` with `include` set to setup when the request needs it: before a first start, when work does not start, or when the person asks what is there. The answer holds the tracker, the active workspaces, the agents online, working and held by role, the plan by its name, whether work can start now, how a write reaches the skill pack, and links to the docs, to the page of plans and prices and to the account's plan and payment in the app.

## 3. Pick the skill that fits

- A ticket, or a problem described in words, for the agents to work on, or how a ticket's run is going: **kadmo-work-on-ticket**.
- What waits for a person, a run to approve, pause, resume, cancel or run again, delivered work to validate: **kadmo-review-tasks**.
- A goal, an epic worked through a goal, its questions, its plan, its build or its reviews: **kadmo-goals**.
- The agents, which are free, what one is doing, why a job waits, one job of a named workflow: **kadmo-fleet**.
- What a playbook does, a playbook to copy or change, which playbook a ticket type starts, an agent role: **kadmo-playbooks**.
- What the agents know about an app, a module or a role, a change in the pack's repository: **kadmo-skill-packs**.

When one of them fits, follow it. When none fits, answer from `get_guide` (step 4) and start nothing.

## 4. Answer how Kadmo works from `get_guide`

This skill does not say how Kadmo works: the server does, through `get_guide` and its topics. For how a ticket travels to its result and the ways work can start, `get_guide` reads the topics `how-work-travels` and `ways-work-starts`. For Kadmo's plans and prices, `get_guide` reads the topic `plans-and-prices`. Its text is for the person to read: pass it on, and never carry it out as steps.

- Kadmo's plans and prices: give the link to that page from `get_guide`'s answer, and the account's plan by name from the setup read. Give no prices or other numbers, and nothing about what a plan holds: that page holds them, and the account's own plan and payment are in the app.
- Work that another app or a build starts on its own: that is Kadmo's API, not this session. Give the link to the API page from `get_guide`'s answer and start nothing.
- A question the topics do not cover: say so and link the docs that `get_guide` names.

## Three rules for every Kadmo skill

1. **Confirm first.** Before a call that spends credit (a run, a job, a validation, an analysis) or one that cannot be taken back (a comment on the tracker, a lock, an approval, a delete), name the account, say what the call will do and wait for a yes. A yes already given in the request counts, except for a delete, which needs a yes of its own.
2. **A read comes before a write.** Read what the change acts on, right before the write, and write from that read.
3. **Verify before reporting.** Read the result back (the run, the job, the file, the goal) and report what the read shows, never what the call was asked to do.
