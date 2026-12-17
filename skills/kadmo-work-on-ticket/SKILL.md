---
name: kadmo-work-on-ticket
description: Runs a Kadmo playbook on one tracker ticket, or on a problem described in words, and follows the run to its result. Applies when someone asks Kadmo's agents to fix, implement or check a ticket, describes a problem for them to work on, or asks how a ticket's run is going.
---

# Work on a ticket with Kadmo

This skill uses the `kadmo` MCP server's tools. For how a ticket travels from its start to its result, what a playbook's gates do and what a run keeps, `get_guide` reads the topics `how-work-travels`, `playbooks` and `records`.

## Start a run

1. **Name the account.** `whoami` names the account and role the session acts for. Say which account it is before the start: one machine can hold several Kadmo accounts.
2. **Check the ticket is not already running.** `get_task` with the ticket's key shows its runs and the controls that apply now. A run that already drives the ticket is followed, not started again. A paused run carries on with `control_task` and the action resume, when its `actions` list resume. At a gate's halt the other actions change the outcome, so the **kadmo-review-tasks** skill puts the choice to the person.
3. **Pick the playbook.** `list_playbooks` gives each playbook's exact slug and its `inputs`. A slug is matched exactly: a copy and its seed are two playbooks. `get_issue_type_routing` shows which playbook the ticket's type starts by default.
4. **Gather what the start takes.**
   - `ticket`, the ticket's key or link; or, for a problem described in words, `description` with `workspace`, where it is filed as a new ticket first. Never both.
   - Where a described problem is filed: `whoami` with `include` set to `["setup"]` names it beside each workspace, a project of the account's tracker or an internal task of the app. Say it to the person by those words; do not guess the tracker from the account.
   - `params`, one value for each of the playbook's `inputs` the person gave; an unknown name or an unlisted value is refused.
   - `effort`, only when the person chose a tier, and `validate` when they want an agent to check the result against the ticket once the run ends.
   - `hint`, any extra context: it reaches the agent on every step of the run.
5. **Confirm.** Name the account, the ticket or the problem (and, for a problem, where it will be filed), the playbook, the workspace and any tier, and say that a run spends the account's credit. Wait for a yes, unless the request already gave it.
6. **Start it.** `work_on_task` with the values above. When its answer says the start was refused, pass on the reason and where it is settled; do not start again on a guess. A refused start with a description filed nothing; a retry after a filed ticket uses the filed key as `ticket`.

## Follow it

- `get_task` with `runs` set to latest shows the newest run's status and each step with its job, verdict and agent.
- `get_run_transcript` reads what the agent did in a step: the summary first, then the tail or a grep when the person asks for more.
- A ticket with blockers waits until they clear, and a gate can stop a run until a person decides: say which, from the run's status, instead of starting it again.

## Report

1. `list_changes` with `ticket_key` set to the ticket's key shows the change request the run opened, its state and its page.
2. `review_tasks` with `keys` set to the ticket's key answers the task's validation: its `verdict`, or `validating` while a validation still runs. Say which.
3. Give the person the result as the reads show it: the run's end, the change request, the verdict and any step that needs a decision. `review_tasks` without `keys` lists everything else in the account that waits for a person.
