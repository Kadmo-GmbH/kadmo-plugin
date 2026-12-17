# Decide: the questions and the answers

The goal's Decide step reads each epic and asks the questions a person answers. `get_goal` names them: each epic's decide part and the goal's `decisions`, each question with its id and options.

## Start or restart an analysis

`analyze_goal_epic` with the goal, the epic and an action:

- analyze starts the epic's analysis, as Run analysis does.
- reanalyze cancels a stopped analysis first, never a live one, and starts afresh.
- plan starts the epic's plan, as Plan this epic does.

An analysis or a plan already driving the epic answers `already_running` with its `run_id`; `force` starts a second one beside it, so ask the person first. Each spends credit: name the account and wait for a yes.

## Answer the questions

`answer_goal_decisions` takes one row per question, by its id, with an option or an answer in words.

- On an App feature goal the answers are posted once as a comment on the epic, under the caller's name, and then the plan starts (or a fresh analysis, with `reanalyze`). The comment cannot be taken back.
- Put every answer to the person first, in the words of the question, and send them in one call: a second call posts a second comment.
- An empty list of answers posts the agent's own calls alone, while nothing needs a person.
- On a Landing website or Documentation site goal it answers the goal's calls, and nothing reaches the tracker.

## Add a note to a running analysis

`add_goal_note` with the goal, the epic and a fact, a constraint or a link, at most 2,000 characters. It posts one comment on the epic, which the analysis reads, and cannot be taken back. It works only while the analysis is queued or running. A note that answers delivered false still reaches the next step through the epic's thread.

## Lock the calls of a site goal

`lock_goal_decisions` approves a Landing website or Documentation site goal's calls: they lock, the goal's epic is created in the tracker with them, and the breakdown starts. It cannot be undone, and every call must be delivered and answerable first. When its answer says the breakdown did not start, the lock and the epic stand; the goal's page starts the breakdown.

## Re-run a phase of a site goal

`rerun_goal_phase` (an admin) runs a site goal's job phase again, and the new job replaces the old one. The phase decide reworks the calls and keeps the answers already picked. A phase that has delivered takes a `note`, the rework hint. It spends credit.
