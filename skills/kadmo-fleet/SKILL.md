---
name: kadmo-fleet
description: Checks Kadmo's agents, starts one job of a workflow on them and follows the job. Applies when someone asks which agents are free, what an agent is doing or why a job waits, or wants a named workflow run or queued, on any agent that fits or on a named one.
---

# Kadmo's agent fleet

This skill uses the `kadmo` MCP server's tools. For what an agent is, its holds, the queue's order and why a job waits, `get_guide` reads the topics `agent`, `queue` and `ways-work-starts`.

## 1. Name the account

`whoami` names the account and role the session acts for. Say which account's agents these are; one machine can hold several Kadmo accounts.

## 2. See the fleet

- `list_agents`: every agent with its status, roles, workspaces, session count, active job and `hold`, the reason an agent with nothing running takes no new job.
- `get_agent_status`: one agent in detail, with a fresh desktop screenshot when `include_screenshot` is true.
- `list_workflows`: the workflows a start takes, with their parameters and options. A disabled workflow starts nothing until an admin enables it.

## 3. Pick the start tool

| The request | The tool |
|---|---|
| One job of a workflow, on any agent that fits | `run_workflow` |
| The same workflow on several tickets, one job each | `queue_jobs` |
| One job that waits for one named agent | `dispatch_agent_job` |
| A playbook on a ticket, or on a problem described in words | `work_on_task`, through the **kadmo-work-on-ticket** skill |

Every job runs in a workspace. If `workspace` is missing, nothing is queued and the answer lists the active workspaces: ask the person which. `hint` is stored with the job, and a workflow step that declares a `hint` parameter receives it; `dispatch_agent_job` takes it inside `params`. A parameter with options takes only one of them.

## 4. Confirm, then start

Name the account, the workflow, the workspace and the agent or tickets, and say that a job spends the account's credit and counts against its daily cap. Wait for a yes, unless the request already gave it. Then call the tool. A refusal names its reason and where it is settled: pass it on and start nothing else.

## 5. Follow the job

The start answers a `queue_item`. `get_job` with that `queue_item` says where the job stands: while it waits, when it becomes eligible, the agent it waits for, why it waits and its place in line; once an agent takes it, its status, agent, steps and the job's own number. `get_job` with `job` reads a job by that number, and `get_run_transcript` with the same number reads what the agent did.

When the person asks why a job waits, answer from `get_job`'s reason, not from a guess. Before a start, `whoami` with `include` set to `["setup"]` says whether a job would run now: not while the dispatcher has stopped, the account's dispatch is switched off or no agent is online. A start is still accepted then, and the job waits.

## Cancel one job

`control_task` with the action cancel_job and the start's `queue_item`, or the job's own number as `job`, in place of `ticket`. A waiting queue item is taken out of the queue and does not start; a job, or a queue item an agent has taken, is cancelled with its session. It cannot be taken back: name the account and the job, and wait for a yes. Every member of the account may cancel one, as in the app. A job of a playbook's run is refused with its ticket named: that is cancelled with `control_task` and the ticket, through the **kadmo-review-tasks** skill. In the app, a queue item is cancelled in Jobs, opened from Agent Fleet, and a job on its own page.

## Change the fleet

`manage_workspace` lists, attaches or detaches the agents that serve a workspace, and `set_agent_roles` replaces the roles an agent may run. Both need the admin role: for a user, say that an admin of the account makes the change. Read `list_agents` first, name the account and the agent, and confirm before the change.
