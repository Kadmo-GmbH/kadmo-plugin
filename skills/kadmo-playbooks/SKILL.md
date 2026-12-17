---
name: kadmo-playbooks
description: Reads and changes how Kadmo runs a ticket, that is the playbooks and their steps, the playbook each ticket type starts and the agent roles. Applies when someone asks what a playbook does, wants a playbook to copy or change, wants a ticket type to start another playbook, or wants a new role or a change to one.
---

# Kadmo's playbooks and agent roles

This skill uses the `kadmo` MCP server's tools. For what a playbook's steps and gates do and what a role gives an agent, `get_guide` reads the topics `playbooks` and `roles`; its list of topics holds one more on how a ticket's type picks its playbook.

## 1. Name the account and the role

`whoami` names the account and the role the session acts for. Every change here needs the admin role. For a user, read and answer, then say that an admin of the account makes the change, and call no write.

## 2. Read a playbook

- `list_playbooks` lists every playbook with its exact slug, its source (a seed, the account's copy of a seed, or its own), whether it is enabled, its roles and its steps in order.
- `get_playbook` with the slug reads one whole: every step with its role, its workflow, its gate, its retries and its loops. Its answer also says whether the caller may change it, and why not.

## 3. Change a playbook

1. **Read it** with `get_playbook` right before the change.
2. **A seed is never changed in place.** A seed is shared by every account, and its read says the caller may not change it. `manage_playbook` first makes the account's own copy of the seed, and the copy is changed. With steps sent, the copy takes them; with none, it is the same as the seed.
3. **Find each step's workflow id.** A step's `workflow_id` is an agent workflow id from `get_pack` with `include` set to `agent_workflows`; it is not a name from `list_workflows`.
4. **Send the whole step list.** `manage_playbook` with the action update replaces the steps whole, so a step that is left out is deleted. Start from the read and change only what the person asked.
5. **Write.** Name the account and the playbook and say what changes. A new playbook, a copy or a change spends no credit and can be set back, so when the request asks for it, make it; when the request only asks a question, ask first. A delete is not one of them: see the next part. The answer names any step that fails a check, with its field.
6. **Read it back** with `get_playbook` and report what it shows.

A step's fields, and what each takes, are in `steps.md` beside this file. A delete of a playbook that no run uses and no ticket type starts deletes it, and nothing brings it back: read it first, name the account and the playbook, and wait for an explicit yes even when the request asked for the delete. A delete of a playbook in use only marks it disabled; the answer names each ticket type that goes back to its default.

## 4. Pick the playbook a ticket type starts

1. `get_issue_type_routing` shows the playbook each issue type starts, and whether that comes from the account's own row or the default.
2. `set_issue_type_routing` with the issue type and the playbook's slug sets the playbook that type starts. The same tool can also have a type make no task, or give a type back its default.
3. Name the account, the type and the playbook. This change spends no credit and can be set back, so when the request asks for it, make it. The answer says what intake now does: report that.

## 5. Add or change a role

- `get_pack` with `include` set to roles lists the account's roles.
- `manage_role` creates a role: it writes the role's file to the account's skill pack and adds the role to the account. An update changes how the role shows in the app, its description or its order. A delete is refused while workflows, agents or files use the role. The role's own text is a file of the pack, changed through the **kadmo-skill-packs** skill.
- A role's slug follows the tool's rules and cannot be changed once the role is created.
- Which agents may run a role is set with `set_agent_roles`, through the **kadmo-fleet** skill.

A role's delete with its files cannot be taken back: ask first. Name the account in every answer that changes something, and read the result back before reporting it.
