---
name: kadmo-review-tasks
description: Goes through the Kadmo tasks that wait for a person. Reads the pool a page at a time, puts each decision to the person, applies the control that fits and starts a validation or publishes a review. Applies when someone asks what in Kadmo waits for them, wants a run approved, paused, resumed, cancelled or run again, or wants delivered work validated.
---

# Review Kadmo's tasks

This skill uses the `kadmo` MCP server's tools. For what a task and a run keep, what a gate decides and why a queued step waits, `get_guide` reads the topics `records`, `playbooks` and `queue`.

## 1. Name the account

`whoami` names the account and role the session acts for. Say which account's tasks these are before the first decision.

## 2. Read the pool a page at a time

- `review_tasks` answers the tasks that need a person, ten a page by default. Ask with `limit` for a larger page, at most fifty, and read on with the `next_offset` the answer gives until there is none, or until the person has what they asked for.
- `scope` set to active adds the running and waiting tasks; `keys` reads named tasks from the whole pool.
- `workspace` set to a workspace's slug keeps that workspace's tasks: the total and the counts are then that workspace's. Each row names its workspace by its slug. An unknown slug is refused; `whoami` with `include` set to `["setup"]` lists the active ones.
- Each row carries its status, its band, the question a halted gate asks, its newest run one line a step, and `actions`, the controls that apply to it now.
- `get_task` reads one task when a row is not enough (with `detail: "full"`, within 100,000 characters, its oldest runs a line each past that); `get_run_transcript` reads what the agent did in a step.

Summarise the page for the person: what waits, why, and what each one can do now. Count the tasks by band from the answer's counts: `needs_action` is the tasks that need a person, and `active` includes them, so the tasks running or waiting are `active` less `needs_action`.

## 3. Put each decision to the person

Nothing in the pool is decided for the person. For each task that needs a decision, say what the gate or the run asks, give the choices its `actions` list now, and wait for the person's choice. The ten actions, and what each one changes, are in the file named actions beside this file: read it before offering a choice.

## 4. Apply the control

- `control_task` with the ticket, the action the person chose and a `reason` in one line. Only an action the task's `actions` list now: anything else is refused.
- Name the account and the ticket when confirming. continue reserves credit, and rerun discards steps: say so before the call.
- The orchestrator takes pause, resume, override, rerun and skip on its next tick, so the answer says applied false. Read the task again with `get_task` before reporting what happened.

## 5. Validate delivered work

`validate_tasks` queues one paid validation job per task: an agent checks the ticket's acceptance criteria against the delivered work and records its verdict. Name the account and the tasks, say that each validation spends credit, and wait for a yes. With `keys` it validates tasks already in Tasks; `again` replaces a verdict already given. Once the job ends, `review_tasks` with those `keys` answers each task's `verdict`.

## 6. Publish a review

When the person wants the triage kept on the Tasks page, `publish_task_review` publishes it in calls that create, append and complete it:

1. The first call, with no `review_id`, starts a review (it supersedes the open one) and answers its `review_id`.
2. Each later call appends suggestions or group drafts with that `review_id`.
3. The last call sends `complete` true and seals it.

A row that fails a check comes back in `rejected` with its reason, while the rest are kept: fix it and append it again. Give the person the review's address from the answer.
