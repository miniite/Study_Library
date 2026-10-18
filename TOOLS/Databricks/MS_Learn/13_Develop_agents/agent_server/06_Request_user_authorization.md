---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_server/06_Request_user_authorization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Server - Request-user authorization

[← Crash recovery](<05_Crash_recovery.md>) · [Compare agent servers on Azure Databricks →](<07_Compare_agent_servers_on_Azure_Dat.md>) · section 6/7 of [Agent Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - AgentKit is the Agent Bricks library for building agents. Its agent server serves agents through the invocation API, with background runs and crash recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server](https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, your agent's tools run with the permissions of the app's service principal. To run a tool with the permissions of the user who sent the request, declare user authorization in `agent.toml`:

- For a managed tool, set `auth = "user"` on the tool entry. The `agentbricks tools add` commands for MCP servers, sandboxes, and Genie Agents write `auth = "user"` by default. Pass `--auth app` to use the app's identity instead.
- For a tool that you write in code, declare the requirement and any API scopes that Agent Bricks can't infer:

  ```toml
  [auth.user]
  required = true
  additional_api_scopes = ["sql"]
  ```

When an agent requires user authorization, `DurableAgentServer` reads the user's credential from the trusted Databricks Apps request headers and keeps it in memory for the active attempt only. The Runtime Store doesn't store the credential. In your handler, get a workspace client for the user from `context.request_auth`:

```python
@app.invoke
async def invoke(input, context: InvocationContext) -> dict:
    user_client = context.request_auth.client_for("user")
    me = user_client.current_user.me()
    return {"answer": f"Hello, {me.user_name}"}
```

`client_for("app")` returns a client that uses the app's service principal. The resolver closes when the attempt ends, so call it inside the handler instead of storing the client. When you run the agent locally with `agentbricks dev`, `client_for("user")` uses your local credentials.

When you deploy, `agentbricks deploy` requests the Databricks Apps user scopes that your tools need. To add missing scopes to an existing app, pass `--allow-user-scope-update`. See [Configure authorization in a Databricks app](<../../19_Apps/auth/_index.md>).

Request-user invocations use the same synchronous, streaming, background, and reconnection APIs. Because the server doesn't store the user's credential, it can't recover an interrupted request-user invocation. The replacement attempt fails with the `MCP_USER_AUTH_RECOVERY_UNSUPPORTED` error before your handlers run.

## Add custom endpoints

`DurableAgentServer` is a FastAPI application. Add routes alongside the invocation API the same way you add them to any FastAPI app:

```python
@app.get("/status")
async def status() -> dict:
    return {"ready": True}
```

## Framework templates

`agentbricks init` generates two directories:

- `agent/` contains your framework code: the model, prompts, and tools.
- `runtime/` contains the adapter that connects the framework to `DurableAgentServer`, and the entrypoint that registers the adapter's invoke and recovery handlers.

The adapter translates each invocation into a call to the framework's agent loop, and translates the framework's output into events and a result. Both templates register a recovery handler. The LangGraph template resumes from its last checkpoint in the session store, and the OpenAI Agents SDK template replays the request in the same session. To bring an existing agent, add an adapter and a `DurableAgentServer` entrypoint, and set `server = "agentbricks"` in the `[agent]` section of `agent.toml`.
