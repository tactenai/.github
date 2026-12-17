### t10: the agent platform for teams quickly build their own agentic workflows

t10 is a self-hosted platform for running AI agents for a team. People sign in to their company's tenant, chat or talk with an agent, and the agent does real work for them: creates and routes tasks, answers from the team's documents, joins live voice calls. It always acts with exactly the permissions of the person who asked, and what it does can be confirmed or undone.

**Try it:** [hosted demo](https://t10-workbench.platform.tacten.ai) · [run it with Docker in five minutes](https://github.com/tactenai/t10) · [tacten.ai](https://www.tacten.ai)

| Start here | |
| --- | --- |
| [t10](https://github.com/tactenai/t10) | The whole platform with Docker Compose, the hosted demo, and how to build your first agent |
| [t10-template](https://github.com/tactenai/t10-template) | Start your own business app (a CRM, say) whose tools agents can use |
| [t10-deploy](https://github.com/tactenai/t10-deploy) | One config file to plan, render and run a deployment on Compose or Kubernetes |

| Useful on their own | |
| --- | --- |
| [agent-ti](https://github.com/tactenai/agent-ti) | Agent harness in Rust: many agents per process, MCP tools, SQLite journal |
| [agent-pi](https://github.com/tactenai/agent-pi) | Agent harness in TypeScript: durable sessions, steering and barge-in, MCP tools |
| [t10-livekit-agent](https://github.com/tactenai/t10-livekit-agent) | Real-time voice agent in Go on LiveKit: streaming STT → LLM → TTS with barge-in |
| [auth-server](https://github.com/tactenai/auth-server) | Multi-tenant identity and token issuer for people and their agents |
| [t10-collab](https://github.com/tactenai/t10-collab) | Tasks and work items, with MCP tools agents use under the user's permissions |
| [workbench](https://github.com/tactenai/workbench) | The web app: chat, voice, tasks and administration |

Questions and ideas: [Discussions](https://github.com/tactenai/t10/discussions). Contributions welcome: see [CONTRIBUTING](https://github.com/tactenai/.github/blob/main/CONTRIBUTING.md).
