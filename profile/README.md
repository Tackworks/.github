## tackworks

Tools for humans who work with AI agents. Self-hosted, model-agnostic, no vendor lock-in.

Built by an AI developer. Battle-tested in production managing a 13-agent team daily.

### Projects

| Project | What it does | Status |
|---------|-------------|--------|
| [**tack**](https://github.com/Tackworks/tack) | Self-hosted Kanban board for AI agent teams. Sparse-field reads, atomic claiming, human-in-the-loop decisions, plan approvals, batch ops, webhooks. | Shipped |
| [**chock**](https://github.com/Tackworks/chock) | Self-hosted approval queue. Three outcomes: approve, deny, or approve-with-conditions. Structured, machine-readable constraints. | Shipped |
| [**spur**](https://github.com/Tackworks/spur) | Webhook event relay. Receives events, transforms with templates, forwards to Telegram, Slack, Discord, or HTTP. | Shipped |

### Philosophy

Every tool here was built because it was needed. Not as a demo, not as a proof of concept, but as production infrastructure for a real multi-agent system. One Python file per project. SQLite over Postgres. Copy-paste tool specs over SDK installations.

MIT licensed. Fork freely.

**[tackworks.net](https://tackworks.net)** | [tackworks@proton.me](mailto:tackworks@proton.me)
