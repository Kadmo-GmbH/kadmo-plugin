---
name: kadmo-playbooks
description: Reads and changes how Kadmo runs a ticket, meaning the playbooks and their steps, the playbook a ticket type starts and the agent roles. Applies when someone asks what a playbook does, wants one copied or changed, wants a ticket type routed to another playbook, or wants a role added or changed.
---

# Kadmo's playbooks, routing and roles

This skill uses the `kadmo` MCP server's tools. For what a playbook's steps and gates do, how a ticket's type picks its playbook and what a role gives an agent, `get_guide` reads the topics `playbooks`, `routing` and `roles`.

## 1. Name the account and the role

`whoami` names the account and the role the session acts for. Every change here needs the admin role. For a user, read and explain, then say that an admin of the account makes the change, and call no write.

## 2. Read a playbook

- `list_playbooks` lists every playbook with its exact slug, its source (a seed, the account's copy of a seed, or its own), whether it is enabled, its roles and its steps in order.
- `get_playbook` with the slug reads one whole: every step with its role, its workflow, its gate and its limits. Its `editable` says whether the caller may change it and why not.

## 3. Change a playbook

1. **Read it** with `get_playbook` in the same turn.
2. **A seed is copied, never edited.** A global seed reads editable false; `manage_playbook` with the action duplicate makes the account's own copy, which is then changed. Without steps the copy is verbatim.
3. **Find the step ids.** A step's `workflow_id` is an agent workflow id from `get_pack` with `include` set to `agent_workflows`; it is not a name from `list_workflows`.
4. **Send the whole step list.** `manage_playbook` with the action update replaces the steps whole, so a step left out is dropped. Start from the read and change only what the person asked.
5. **Write.** Name the account and the playbook and say what changes. A create, a duplicate or an update spends no credit and can be set back, so when the request asks for it, make it; when the request only asks a question, ask first. A delete is not one of them (see below). The answer names any step that fails a check, with its field.
6. **Read it back** with `get_playbook` and report what it shows.

A step's fields, and what each takes, are in `steps.md` beside this file. A delete of a playbook no run or rule uses removes it for good, and nothing brings it back: read it first, name the account and the playbook, and wait for an explicit yes even when the request asked for the delete. A delete of a playbook in use disables it instead; the answer names the ticket types that fall back to their default.

## 4. Route a ticket type

1. `get_issue_type_routing` shows the playbook each issue type starts, and whether that comes from the account's own row or the default.
2. `set_issue_type_routing` with the action set, the issue type, the mapping run and the playbook's slug routes the type; the mapping skip makes no task for it; the action clear returns the type to its default.
3. Name the account, the type and the playbook. A routing change spends no credit and can be set back, so when the request asks for it, make it. The answer says what intake now does: report that.

## 5. Add or change a role

- `get_pack` with `include` set to roles lists the account's roles.
- A skill pack is what Kadmo's agents know, the files an agent reads before a job, and is not one of Claude's skills. `manage_role` with the action create writes the role's file to the account's skill pack and registers it; update changes its label, colour, description or order; delete is refused while workflows, agents or files use it. The role's own text is a file of the pack, changed through the **kadmo-skill-packs** skill.
- A slug is lowercase, at most twelve characters, and fixed once made.
- Which agents may run a role is set with `set_agent_roles`, through the **kadmo-fleet** skill.

A role's delete with its files cannot be taken back: ask first. Name the account in every answer that changes something, and read the result back before reporting it.
