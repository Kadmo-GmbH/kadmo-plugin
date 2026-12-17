---
name: kadmo-skill-packs
description: Changes a file of a Kadmo skill pack, which holds what Kadmo's agents know, without overwriting someone else's edit. Applies when someone asks to add, update or remove what Kadmo's agents know about an app, a module or a role, or when a commit or a pull request merged in the pack's repository has not reached the agents.
---

# Change what Kadmo's agents know

This skill uses the `kadmo` MCP server's tools. For what reaches an agent from the pack and when, `get_guide` reads the topic `what-reaches-an-agent`.

## 1. Name the account

`whoami` names the account and role the session acts for. Writes, new areas and deletes need the admin role: for a user, read and answer, then say that an admin of the account makes the change. Say which account's pack it is before any write.

## 2. Orient

`get_pack` returns the pack's repository, its domains, how close it is to its limit, and what a write does there: a commit, a push, a pull request, or a refusal. On a pull-request pack nothing is live until a person merges.

**A change outside Kadmo.** When the person merged a pull request in the pack's repository or put a commit there directly, or `whoami` with `include` set to setup says the app has not read the pack yet, call `sync_pack` first: it reads the repository again, and the app and its agents then read the new content. After a write that ends in a commit or a push, the pack is read again by itself, and no `sync_pack` is needed.

## 3. Edit a file

1. **Find the file.** `list_pack_files` lists the pack's files with their `base_sha`.
2. **Read it.** `read_pack_file` returns the content and the `base_sha` to send back. If it reports `truncated` true, read again with `max_bytes` of at least its `bytes`, because a shortened body written back deletes the rest of the file.
3. **Check the edit.** Call `write_pack_file` with the file's complete new body, its `base_sha` and `dry_run` true. It runs every check and writes nothing.
4. **Write.** Name the account and the file, and call it again without `dry_run`. If it answers `stale_base_sha`, someone else changed the file: apply the edit to the content that answer carries and send it with the new sha.
5. **New areas.** `scaffold_pack_node` creates a new module under a domain, or a whole new domain with its first files; `write_pack_file` then writes their content.

## 4. Delete a file or a domain

`delete_pack_node` deletes a file in one commit; only reverting that commit in the pack's repository brings it back.

- Its `base_sha` is the sha read right before the delete: a file's from `list_pack_files` or `read_pack_file`.
- A whole domain is deleted with every file in it: the tool takes the domain's name exactly, to confirm, and the domain's sha from `list_pack_files` when it includes folders.
- Read the file or the domain first, name the account and what goes, and wait for an explicit yes.

## 5. Workflows

Workflow YAML is read with `read_pack_file` and `workflow`, not `path`: a shared default workflow reads back empty by path. It is written through `manage_workflow` with the action edit_source and the `base_sha` of that read, which also makes the account's copy the one that runs.

## 6. Say when it lands

A commit is live in the app at once and reaches agents within about five minutes; a pull request reaches them once a person merges it and `sync_pack` has run. Read the file back before reporting. Names in a pack follow the library's rules: pack titles and module names read as plain noun phrases and do not repeat a word between a child and its pack.
