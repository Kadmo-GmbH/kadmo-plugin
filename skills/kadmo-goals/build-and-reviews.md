# Plan, Build and the reviews

## The windows and the holds

After a Decide delivery that asks nothing, and after a plan lands its tasks, a window counts down before the next step starts on its own. A hold stops the goal before a step until a person releases it.

`release_goal_hold` with the goal, the epic, the step (plan or build) and an action:

- start fires the window now, or releases a reached hold. The plan or the build then starts and spends credit. On the step plan, when no one has posted on the epic's analysis yet, it first posts the agent's calls as a comment on the tracker's epic, which stays: name the account and the goal and wait for a yes.
- hold stops the window counting.

If its answer says ok false with commented true, the comment landed and a later step failed: report it and do not call again.

## Pull stories into Tasks

`pull_goal_tasks` pulls a goal's stories into Tasks as Pending and, with `approve`, starts them, as the goal page's Add and Start do.

- `scope` all pulls every story not in Tasks; wave or epic pulls the stories in `keys`; `keys` alone pulls exactly those.
- Each story takes its issue type's playbook, or `playbook_id` for a single key.
- A story a review holds is skipped unless `override_holds`; a session story only with `override_session` and its key. Both need the goal's owner or an admin.
- The answer's `not_pulled` names each story left out and why: pass it on.

With `approve` the call starts runs that spend credit: name the account and the stories and wait for a yes. At most 200 stories a call.

## A step only a person can do

`get_goal` lists the `operator_steps`, the steps a person does outside Kadmo, such as a domain's setting. `complete_goal_step` marks one done, and the tasks behind it then start; `not_needed` with a `reason` marks it not needed. Ask the person whether the step is really done before marking it.

## The reviews of a site goal

`get_goal` says in its reviews whether a design or a launch review can be approved and which wave it releases. `approve_goal_review` approves one, and it cannot be undone:

- design makes the delivered mock the contract the build follows.
- launch takes the staged page live on its domain.

Then the wave the review held goes to Tasks as Pending. If that release fails, the approval stands, and `pull_goal_tasks` with `scope` wave and the wave's keys retries it.

## Validate the delivered work

`validate_tasks` with the goal queues one paid validation per done task with no verdict; with `keys` it validates those tasks of the goal. An agent checks each task's acceptance criteria against the delivered work. Name the account and the tasks and wait for a yes.
