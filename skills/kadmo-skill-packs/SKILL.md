---
name: kadmo-skill-packs
description: Changes a file of a Kadmo skill pack, which holds what Kadmo's agents know, without overwriting someone else's edit. Applies when someone asks to add, update or remove what Kadmo's agents know about an app, a module or a role, or to pick up a change made in the pack's repository.
---

# Change what Kadmo's agents know

This skill uses the `kadmo` MCP server's tools. A skill pack is what Kadmo's agents know, the files an agent reads before a job, and is not one of Claude's skills. For what reaches an agent from the pack and when, `get_guide` reads the topic `what-reaches-an-agent`.

## 1. Name the account

`whoami` names the account and role the session acts for. Writes, scaffolds and deletes need the admin role: for a user, read and explain, then say that an admin of the account makes the change. Say which account's pack it is before any write.

## 2. Orient

`get_pack` returns the pack's repository, its domains, its size against the limit, and what a write does there: a commit, a push, a pull request, or a refusal. On a pull-request pack nothing is live until a person merges.

**A change made outside.** When the person merged a pull request or pushed to the pack's repository, or `whoami` with `include` set to setup says the pack is not mirrored yet, call `sync_pack` first: it pulls the repository and recomputes what the app reads from it. A write in commit or push mode syncs on its own.

## 3. Edit a file

1. **Find the file.** `list_pack_files` lists the pack's files with their `base_sha`.
2. **Read it.** `read_pack_file` returns the content and the `base_sha` to send back. If it reports `truncated` true, read again with `max_bytes` of at least its `bytes`, because a shortened body written back deletes the rest of the file.
3. **Check the edit.** Call `write_pack_file` with the file's complete new body, its `base_sha` and `dry_run` true. It runs every check and writes nothing.
4. **Write.** Name the account and the file, and call it again without `dry_run`. If it answers `stale_base_sha`, someone else changed the file: apply the edit to the content that answer carries and send it with the new sha.
5. **New areas.** `scaffold_pack_node` creates a new module under a domain, or a whole new domain with its starter files; `write_pack_file` then fills them.

## 4. Remove a file or a domain

`delete_pack_node` removes one file in one commit that only the repository's history undoes.

- Its `base_sha` is the node's sha read in the same turn: a file's from `list_pack_files` or `read_pack_file`.
- A whole domain is removed with `recursive` and `confirm` set to the host exactly, and the host's tree sha from `list_pack_files` with `include_dirs`.
- Read the node first, name the account and what goes, and wait for an explicit yes.

## 5. Workflows

Workflow YAML is read with `read_pack_file` and `workflow`, not `path`: a shared default workflow reads back empty by path. It is written through `manage_workflow` with the action edit_source and the `base_sha` of that read, which also makes the account's copy the one that runs.

## 6. Say when it lands

A commit is live in the app at once and reaches agents within about five minutes; a pull request reaches them after its merge and a `sync_pack`. Read the file back before reporting. Names in a pack follow the library's rules: pack titles and module names read as plain noun phrases and do not repeat a word between a child and its pack.
