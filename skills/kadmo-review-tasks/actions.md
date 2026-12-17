# The ten actions of a task

`control_task` takes one action a time, and only one the task's `actions` list now. The list changes as the run moves, so read it again with `get_task` or `review_tasks` before each call.

| Action | When it is offered | What it changes | Can it be taken back |
|---|---|---|---|
| approve | A Pending task | The task is approved and starts when its blockers allow; the run spends credit | No: a started run is stopped with cancel |
| pause | A running run, or one waiting between steps | The run holds before its next step; a step in flight finishes first | Yes, with resume |
| resume | A run paused by a person | The run carries on from where it held | Yes, with pause |
| cancel | A run that has not ended | The run ends as cancelled; what the ticket blocks stays held | No |
| done | A run that has not ended | The run ends as delivered and nothing more is dispatched; what waits on the ticket is released | No |
| override | A run halted at a gate | The gate is passed and the run goes on to the next step, whatever the gate's verdict was | No |
| rerun | A run halted at a gate, or paused by a person | The step `from_step` names and every later one run again; their results are discarded | No |
| skip | A run waiting out a spacing between steps | The wait is cut short and the next step starts now | No |
| continue | A run that ended early and can carry on | The run is relaunched at its next pending step; it reserves credit | No |
| cancel_job | A run with a job running now | That job stops and the run halts at its step for a decision | No |

cancel_job also takes a queue item's or a job's own number, `queue_item` or `job`, in place of `ticket`, for a job that `run_workflow`, `queue_jobs` or `dispatch_agent_job` started: the **kadmo-fleet** skill follows those.

## Putting the choice to the person

- Say what the gate or the run asks, in the words of the halted question the row carries.
- Offer only the actions the row lists, each with what it changes from the table above.
- For rerun, ask from which step: `from_step` is the step's index as `get_task` numbers it, from zero, and no later than the step the rerun action names.
- A paused run the person paused is resumed; a run halted at a gate is decided with override, rerun, done or cancel. Resume does not pass a gate.
- Write the person's reason in `reason`: it is kept on the run's activity with the caller's name.
