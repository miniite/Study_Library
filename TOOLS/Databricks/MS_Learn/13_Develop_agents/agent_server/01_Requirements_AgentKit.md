---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_server/01_Requirements_AgentKit"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Server - Requirements + AgentKit

[← overview](<_index.md>) · [Register your agent →](<02_Register_your_agent.md>) · section 1/7 of [Agent Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - AgentKit is the Agent Bricks library for building agents. Its agent server serves agents through the invocation API, with background runs and crash recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server](https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- Python 3.10 and above.
- The `databricks-agentbricks` package, which includes AgentKit. Projects that you create with `agentbricks init` declare it as a dependency.

AgentKit is the Agent Bricks library for building agents that run on Agent Runtime. It provides the agent server that serves your agent, plus clients and helpers for agent memory, agent sessions, tracing, and authentication. Projects that you create with the [Agent Bricks CLI](<../agent_bricks_cli/_index.md>) use AgentKit by default.

### Agent server

AgentKit provides its agent server through the `DurableAgentServer` class. The agent server wraps your agent loop in an HTTP server that serves the invocation API, tracks each run, and recovers runs that a crash or restart interrupts. It provides:

- **One API for every request mode**: Synchronous, streaming, and background invocations, plus stream reconnection, all served by the same handler.
- **Idempotent invocations**: A client-generated invocation ID ensures that a retried request doesn't start a duplicate run.
- **Ordered sessions**: Invocations in the same session run one at a time, in order.
- **Persistent run state**: When deployed, run status, events, and results survive worker restarts.
- **Crash recovery**: The server detects interrupted runs and starts a replacement attempt.
- **Request-user authorization**: Tools can act with the permissions of the user who sent the request.
- **Custom endpoints**: The agent server is a FastAPI application, so you can add your own routes.

### What AgentKit includes

AgentKit is the `databricks_agentkit` Python library. It exports the following:

| Export | Description |
| --- | --- |
| `DurableAgentServer`, `InvocationContext` | The agent server and the context that it passes to your invoke and recovery handlers. |
| `AgentKitClient` | A client for agent memory and agent session stores. It creates and gets stores, and exposes the stores' memories and sessions as `Memory`, `MemoryStore`, `MemorySearchResult`, `Session`, `SessionStore`, and `SessionItem` objects. |
| `configure_tracing`, `start_trace` | Set up MLflow tracing for the agent, and start a trace around a unit of work. |
| `workspace_client`, `workspace_headers` | Create an authenticated Databricks SDK `WorkspaceClient`, or get authentication headers for direct HTTP calls, from the agent's environment. |
| `list_ai_gateway_model_services` | List the model services that the agent can call through Unity Gateway. |

The library also includes framework helpers in `databricks_agentkit.langgraph` and `databricks_agentkit.openai`, which the generated templates use to connect each framework to the session store. For the memory and session APIs, see [Agent memory](<../managed_memory/_index.md>) and [Agent sessions](<../managed_sessions/_index.md>).
