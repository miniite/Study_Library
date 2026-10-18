---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_server/03_Invocation_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Server - Invocation API

[← Register your agent](<02_Register_your_agent.md>) · [Run state →](<04_Run_state.md>) · section 3/7 of [Agent Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - AgentKit is the Agent Bricks library for building agents. Its agent server serves agents through the invocation API, with background runs and crash recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server](https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`DurableAgentServer` serves the invocation API at `/api/invocations`:

- `POST /api/invocations` starts an invocation. By default, the request waits for the result. Set `stream` to receive events as Server-Sent Events, or `background` to return immediately with a status URL.
- `GET /api/invocations/<id>` returns an invocation's status and, after it completes, its output.
- `GET /api/invocations/<id>/events?after=<event-id>` streams stored events, so a client can reconnect after a dropped connection.

For request fields, examples, and response formats, see [Query agents deployed on Azure Databricks](<../query_llms/_index.md>).

### Idempotency

Clients send a UUID `id` with every invocation. The server treats the ID as an idempotency key while it retains the invocation record: resending the same request returns the existing invocation instead of running the agent again. Reusing an ID for a different request returns a `409` error.

### Sessions

Clients can send a `session_id` to group invocations into one conversation. The server stores the session ID separately from `input`, passes it to your handler as `context.session_id`, and runs invocations that share a session ID one at a time, in order. The server doesn't infer a session from the invocation ID or the input. Without a session ID, an invocation is sessionless.
