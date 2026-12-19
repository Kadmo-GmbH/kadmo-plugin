---
name: kadmo-goals
description: Reads and moves a Kadmo goal, from where it stands through its decisions, its plan, its build and its reviews, and marks every step that cannot be taken back. Applies when someone asks about a goal or an epic worked through a goal, wants a goal's questions answered, its plan or build started or a review approved, or wants a goal created, imported, changed or deleted.
---

# Work a Kadmo goal

This skill uses the `kadmo` MCP server's tools. For what a goal is, its phases and where it waits for a person, `get_guide` reads the topic `goals`.

## 1. Name the account

`whoami` names the account and role the session acts for. Say which account the goal belongs to before any write. Most goal writes need the goal's owner or an admin, and some need an admin: a refusal says which.

## 2. Find the goal and where it stands

- `list_goals` lists the goals with their handle, stage, status, owner and whether each needs the caller. `include_settled` adds the shipped ones; `workspace` narrows them to one workspace.
- `get_goal` with the handle reads the goal as its page shows it: its epics and loose issues, the waves, its stories a page at a time, and the parts the other goal tools act on (holds, each epic's decide and build, the decisions, the reviews and the `operator_steps`). It writes nothing. Read on with `offset` when the person asks about stories beyond the first page.

Tell the person the stage, what the goal waits for and who it waits for. A goal that waits for a person waits at Decide for an answer, before Plan or Build at a hold, at a review, or at a step only a person can do.

## 3. Steps that cannot be taken back

These calls leave something that no later call removes. Before each, name the account and the goal, say what stays, and wait for the person's yes:

- **`answer_goal_decisions`** posts a comment on the tracker's epic under the person's name, then starts the plan. A second call posts a second comment.
- **`add_goal_note`** posts a comment on the tracker's epic.
- **`release_goal_hold`** with the action start on the step plan fires the plan's window: when no one has posted on the epic's analysis yet, it posts the agent's calls as a comment on the tracker's epic, then starts the plan.
- **`lock_goal_decisions`** locks the calls of a Landing website or Documentation site goal, creates its epic in the tracker and starts its breakdown.
- **`create_goal`** writes a new epic in the tracker from the brief with `epic` create, and with `epic` left out where the New goal page writes one for the goal's type and tracker; an `epic` list, even an empty one, writes none. The epic stays when the goal is deleted.
- **`approve_goal_review`** approves a design or a launch review; a launch takes the page live.
- **`delete_goal`** deletes the goal and what only it holds.

## 4. Move the goal

Each phase has its reference file beside this one; read it before the phase's first write.

- **Decide.** The analysis asks questions, the person answers, and the answers start the plan. `analyze_goal_epic`, `answer_goal_decisions`, `add_goal_note`, `lock_goal_decisions` and `rerun_goal_phase`: see the file named decisions beside this file.
- **Plan and Build.** The plan breaks each epic into tasks; the build pulls them into Tasks and starts them. `release_goal_hold`, `pull_goal_tasks`, `complete_goal_step`, `approve_goal_review` and `validate_tasks`: see the file named build-and-reviews beside this file.
- **The goal itself.** Creating, importing, changing, closing and deleting a goal. `create_goal`, `import_goals`, `update_goal`, `set_goal_members`, `set_goal_status`, `set_goal_step_playbook`, `close_goal_epics`, `set_goal_epic_status` and `delete_goal`: see the file named definitions beside this file.

A call that starts an analysis, a plan, a build or a validation spends the account's credit: name the account and say so before it.

## 5. Verify

Read the goal again with `get_goal` after a write and report what it shows. A tool that answers ok false with commented true has posted its comment and failed a later step: say that, and do not call it again, since a second call posts a second comment.
