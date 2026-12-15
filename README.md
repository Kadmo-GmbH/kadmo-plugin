# Kadmo

Kadmo runs AI agents on your team's tickets. This plugin connects Claude Code or Cursor to your Kadmo account through Kadmo's hosted MCP server, so you can dispatch work to your agents, follow tasks and runs, and edit your knowledge pack and playbooks from your coding tool.

## About Kadmo

Kadmo is an [AI agent platform](https://kadmo.ai/) for agentic engineering: it runs Claude Code, Codex and your other AI coding agents as one team on your own cloud. Each agent works in its role, on its own machine and inside your tools, and nothing moves on before the gate at its handoff passes.

Each [Claude Code agent](https://kadmo.ai/platform/ai-coding-agents) is a Linux machine of its own, with a desktop, Google Chrome and a terminal: it picks up jobs from tasks, playbooks and chats, works in your repositories and reports what it did.

Teams that also use OpenAI run a [Codex agent](https://kadmo.ai/compare/codex-alternative) in Kadmo for work that spans more than one ticket, and keep Codex for the changes they want to drive themselves.

## What's in it

- **Kadmo's hosted MCP server**, over Streamable HTTP with OAuth. You see the tools your role in the account allows.
- **Three skills** that use it:
  - **kadmo-work-on-ticket**: run a playbook on a ticket and follow the run.
  - **kadmo-fleet**: check your agents and dispatch a workflow to one.
  - **kadmo-skill-pack-authoring**: change a knowledge-pack file safely.

## Sign-in

The server signs you in with your Kadmo account over OAuth. The first time a skill reaches for it, your coding tool opens Kadmo's sign-in in your browser. Your client registers itself, so there is no client ID or key to copy.

## What the tools can do

You see the tools your role in the account allows: a member runs and follows work, and an admin also changes how the account is set up. Every tool is marked read-only or not, and the tools that may delete, overwrite or start work are marked destructive. The [tool reference](https://docs.kadmo.ai/mcp/tools) describes each one.

The read-only tools list and read your agents, workflows, playbooks, tasks, runs and their transcripts, goals, change requests and knowledge pack. The other tools change something, in Kadmo or in the tools your account connects to it:

- **Send work to agents.** Start, queue or send a job, a playbook run on a ticket, a validation or an analysis to one of your account's agents. Text you add to a job is stored with it, shown in Kadmo and available to the agent as context.
- **Spend credit.** Jobs and runs spend your account's Kadmo credit and are subject to its daily cap. No tool makes a payment, buys credit or changes your plan.
- **Post to your tracker.** Comment on a goal's epic with a note or your answers, create a goal's epic, and move an epic to another status or mark it done. A comment cannot be taken back.
- **Publish.** Publish review suggestions to the Tasks page in Kadmo, and commit a change to your knowledge pack's repository, directly or as a pull request. A commit reaches your agents within minutes.
- **Delete.** Delete a goal, a playbook, an agent role, or files and folders of your knowledge pack, overwrite a pack file, and take epics and issues out of a goal. A deleted goal cannot be restored, and a deleted pack file comes back only by reverting its commit.
- **Change the setup.** Create and change playbooks, agent roles and workflows, switch a workflow on or off, choose which playbook each ticket type starts, and create or import goals.
- **Change access.** Attach an agent to a workspace or detach it, and set the roles an agent may run. No tool adds people to your account or changes their role in it.
- **Control runs and goals.** Approve a task, pause, resume, cancel or finish a run, pass a gate, run steps again, move a goal through its steps and hand it to another owner.

Deleting, changing access, changing the setup and committing to the knowledge pack need the admin role. Posting on a goal's epic needs the goal's owner or an admin, and moving its epics needs an admin.

## Examples

Ask in your own words, for example:

- "Which of my Kadmo agents are free, and what is each one working on?"
- "Run the bug-fix playbook on PROJ-142 and tell me when the run needs a decision."
- "How is the run on PROJ-142 going? Show me what the agent did in its last step."
- "Add to our knowledge pack that the checkout page's coupon field takes upper case only."

## Your data

The plugin runs nothing on your computer: it has no hooks, no scripts and no local server. Through the plugin, your coding tool connects only to Kadmo's server at app.kadmo.ai, over HTTPS and signed in as you. The server reads and changes data in your Kadmo account and, through your account, in the tracker and repositories it connects. What you send with a call, such as a job's text, is stored in your account. Kadmo's [privacy policy](https://kadmo.ai/privacy) says what Kadmo collects, why, and for how long.

## Troubleshooting

- **Sign-in doesn't open.** Connect to the Kadmo server again from your coding tool's list of MCP servers. Sign-in needs a Kadmo account that belongs to your team's account.
- **A tool is missing or refused.** You see only the tools your role allows, and some need the admin role or the goal's owner. Ask an admin of your Kadmo account.
- **A job doesn't start.** When a tool refuses, its answer says why: often the account's credit or daily cap, or no workspace given. A queued job waits for an online agent that holds its role.
- **A run waits.** A ticket with blockers waits until they clear, and a gate can stop a run until someone decides. The run's status says which.
- **Still stuck?** Write to [Kadmo support](https://kadmo.ai/support).

## Links

- [Documentation](https://docs.kadmo.ai/mcp/overview)
- [Tool reference](https://docs.kadmo.ai/mcp/tools)
- [Privacy](https://kadmo.ai/privacy)
- [Terms](https://kadmo.ai/terms)
- [Support](https://kadmo.ai/support)

## Licence

Apache-2.0, see [LICENSE](LICENSE). The licence covers this repository: the manifests, the skills and the documentation. The Kadmo service has its own terms.
