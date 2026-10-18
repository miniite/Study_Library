---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_server/02_Register_your_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Server - Register your agent

[← Requirements + AgentKit](<01_Requirements_AgentKit.md>) · [Invocation API →](<03_Invocation_API.md>) · section 2/7 of [Agent Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - AgentKit is the Agent Bricks library for building agents. Its agent server serves agents through the invocation API, with background runs and crash recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server](https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a project with `agentbricks init`, the CLI does this for you. The generated `runtime/main.py` creates the server and registers the template's invoke and recovery handlers, so you only edit the agent code in `agent/`. Follow the steps in this section to bring an existing agent or to write your own handler.

Create a `DurableAgentServer` and register an async invocation handler with `@app.invoke`. The handler receives the request's `input` and an invocation context, and returns a JSON-serializable result. Publish progress as events with `context.emit`.

```python
from databricks_agentkit import DurableAgentServer, InvocationContext

app = DurableAgentServer()

@app.invoke
async def invoke(input, context: InvocationContext) -> dict:
    await context.emit({"type": "status", "message": "Looking that up"})
    answer = await run_my_agent(input, session_id=context.session_id)
    return {"answer": answer}
```

You can register one invocation handler, and the server doesn't start without one. The handler serves every request mode: the client chooses whether to wait for the result, stream events, or run in the background.

To run the server locally, start it with `agentbricks dev`. Projects that you create with `agentbricks init` include an entrypoint that runs the server with Uvicorn, and an `app.yaml` file that starts the same entrypoint after you deploy.

### Invocation context

The handler's second argument is an `InvocationContext`:

| Attribute | Description |
| --- | --- |
| `invocation_id` | The ID that the client sent for this invocation. |
| `session_id` | The session that the invocation belongs to, or `None` if the client didn't send one. |
| `attempt` | The attempt number. The first attempt is `1`. |
| `is_recovery` | `True` when the recovery handler is running a replacement attempt. |
| `emit(event)` | Stores a JSON event, delivers it to streaming clients, and returns the event's position in the stream. |
| `request_auth` | The request-user credential resolver, when the agent requires [request-user authorization](#user-auth). Otherwise, `None`. |
