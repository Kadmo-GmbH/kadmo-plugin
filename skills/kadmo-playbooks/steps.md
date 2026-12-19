# A playbook step's fields

`get_playbook` answers every field of every step. `manage_playbook` takes the whole list back: a step is sent with all its fields, changed or not.

| Field | What it holds |
|---|---|
| `kind` | An agent step, or a step that only sets the ticket's status |
| `role` | The role whose agent takes the step, such as se, qa or pm |
| `workflow_id` | The agent workflow the step runs, an agent workflow id from `get_pack` with `agent_workflows` |
| `status_on_entry` | The ticket's status set when the step starts |
| `delay_ms` | A wait before the step starts, in milliseconds |
| `gate` | What each verdict of the step does: pass, stop, pause, retry, or the run goes back to an earlier step |
| `max_attempts` | How many times a retry runs the step before the run pauses for a person |
| `max_loops` | How many times the run goes back to an earlier step before the run pauses for a person. The step it goes back to is a field of its own in `get_playbook`'s answer |
| `hint` | Text the agent reads on this step |
| `effort` | The effort tier of the step; empty, the playbook's default |
| `agentic_app` | The coding app the step runs; empty, the playbook's default |

## Rules a save is checked against

- At least one agent step, each with a role, a workflow id and a gate.
- A gate's verdicts come from that workflow's vocabulary; a verdict the gate does not cover pauses the run.
- A failure names the step and the field, one at a time: fix it and send the whole list again.

A step's `effort` is not checked against the account's tiers: an unknown tier is saved, and the step runs on the account's default tier without a word. Take the tier's slug from `get_pack` with `effort_tiers`.

## Changing a step

- To change one step, take the list from the read, change that step's fields, and send the whole list.
- To add a step, put it at its place in the list; to remove one, leave it out. When a step moves, a step that goes back to it is changed with it.
- A playbook's own fields (`name`, `description`, `is_enabled`, `default_effort`, `default_agentic_app`, `sync_jira_status_default`) are sent beside the steps.
