# The goal itself

Every call here needs an admin, except `update_goal` for a change of owner or the owner's bell alone, which the goal's owner may make. Name the account before each.

## Create a goal

`create_goal` makes a goal as the New goal page does, with its `name` and a `brief`, the text its epic is written from and its analysis reads.

- `workspace`, an active workspace's slug; with several and none named, the call is refused with the list: ask the person.
- `type` is portfolio (an App feature, the default), landing-website or docs-site; `recipe` brings a saved recipe's type, path and holds instead.
- `epic` create writes a new epic in the tracker from the brief; epic keys or links link existing ones.
- `holds` stops the goal before a step; `analyze` false keeps the analysis from starting.

The analysis, and a site goal's scope job, spend credit, and a new epic is written to the tracker: say both before the call.

## Import epics as goals

`import_goals` without `epics` lists the tracker's epics that no goal holds yet. With `epics` it makes one App feature goal per epic, in the workspace bound to the epic's project, and runs no analysis. `pull` also pulls each new goal's stories into Tasks, as `pull_goal_tasks` does, which can start runs.

## Change a goal

- `update_goal` changes the name, the description, the holds (merged over the current ones), the workspace, the owner or the owner's bell. Nothing is written to the tracker.
- `set_goal_members` adds or removes the goal's member epics and issues; nothing is written to the tracker and no analysis starts.
- `set_goal_step_playbook` attaches a playbook to a Decide or Plan step where the goal's path runs nothing, and starts that step on the goal's epics at once, which spends credit.

## Close a goal

- `set_goal_status` places the goal at a phase, sets it done or clears its manual status. A mark never stops a job.
- `close_goal_epics` moves a settled goal's open Jira epics to Done through the board's own transition; an epic another goal holds stays open.
- `set_goal_epic_status` moves one epic to another status of its tracker by name. A done status waits until the epic's tasks are done.

Both of the last two change the tracker for everyone who reads it: say so before the call.

## Delete a goal

`delete_goal` deletes the goal and what only it holds: its members, steps, decisions, intake, notices, chats and stored files. It cannot be undone. The tracker's epics and issues, the tasks with their runs and the goal's queued jobs stay. Read the goal first, name it and the account, and wait for an explicit yes.
