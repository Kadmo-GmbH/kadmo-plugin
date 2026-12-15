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

Tools are marked read-only or destructive. Dispatching a job runs it on one of your account's agents. A job can spend your account's credit and is subject to its daily cap. Text you add to a job is stored with it, shown in Kadmo and available to the agent as context.

## Links

- [Documentation](https://docs.kadmo.ai/mcp/overview)
- [Tool reference](https://docs.kadmo.ai/mcp/tools)
- [Privacy](https://kadmo.ai/privacy)
- [Terms](https://kadmo.ai/terms)
- [Support](https://kadmo.ai/support)

## Licence

Apache-2.0, see [LICENSE](LICENSE). The licence covers this repository: the manifests, the skills and the documentation. The Kadmo service has its own terms.
