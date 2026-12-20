<img src="header.png" alt="Shared email for humans and agents. Every inbox you run, in one place." width="100%">

[Repliqo](https://repliqo.app) runs every inbox in one place: support@, billing@ and hello@ across your domains, Gmail, Outlook and iCloud. Your team and your AI agents work the same queue, each under their own name, with permissions you control.

## Connect your agent

Repliqo's MCP server is at `https://api.repliqo.app/mcp`. Your agent sees only the inboxes you choose, and what it writes can wait for a person's approval.

| Agent | How |
| --- | --- |
| Claude | [Connector directory](https://claude.ai/directory/repliqo) |
| Hermes Agent | [repliqo/agent-plugin](https://github.com/repliqo/agent-plugin), [setup](https://docs.repliqo.app/mcp/hermes/) |
| OpenClaw | `openclaw skills install @repliqo/repliqo` ([ClawHub](https://clawhub.ai/repliqo/skills/repliqo), [setup](https://docs.repliqo.app/mcp/openclaw/)) |
| Any MCP client | [Connect](https://docs.repliqo.app/mcp/connect/) |

`npx repliqo connect` starts an agent on your own machine when it's assigned a conversation, mentioned in a note, or gets a reply ([how](https://docs.repliqo.app/mcp/machine/), [source](https://github.com/repliqo/cli)).

`npx repliqo login`, then `npx repliqo inbox`, `reply`, or any Repliqo tool as a command, works your email from a terminal, a script or an agent's shell ([how](https://docs.repliqo.app/mcp/cli/)).

## Links

[Website](https://repliqo.app) · [Docs](https://docs.repliqo.app) · [X](https://x.com/repliqo) · [LinkedIn](https://www.linkedin.com/company/repliqo-app) · [hello@repliqo.app](mailto:hello@repliqo.app)
