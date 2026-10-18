---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_server/04_Run_state"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Server - Run state

[← Invocation API](<03_Invocation_API.md>) · [Crash recovery →](<05_Crash_recovery.md>) · section 4/7 of [Agent Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - AgentKit is the Agent Bricks library for building agents. Its agent server serves agents through the invocation API, with background runs and crash recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server](https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`DurableAgentServer` stores each invocation's request, status, heartbeats, events, and result in a Runtime Store.

- **Local development**: `agentbricks dev` uses an in-process Runtime Store. The invocation API behaves the same way, but run state is lost when the process stops, and the server doesn't restart interrupted work.
- **Deployed agents**: `agentbricks deploy` provisions a dedicated database for each deployment's Runtime Store in a Azure Databricks-managed Lakebase project, and reuses it when you redeploy. You can't use your own Lakebase project for the Runtime Store, and you don't create or bind it yourself. Results and events survive worker restarts, and any instance of the agent can serve status and reconnection requests. `agentbricks deployments delete` removes the Runtime Store with the deployment.

The Runtime Store holds the server's execution state. It's separate from the [session and memory stores](<../stateful_agents.md>) that your agent uses for conversation history and long-term memory.
