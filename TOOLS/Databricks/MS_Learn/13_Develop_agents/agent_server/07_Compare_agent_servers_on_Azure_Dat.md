---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_server/07_Compare_agent_servers_on_Azure_Dat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Server - Compare agent servers on Azure Databricks

[← Request-user authorization](<06_Request_user_authorization.md>) · [overview ↑](<_index.md>) · section 7/7 of [Agent Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - AgentKit is the Agent Bricks library for building agents. Its agent server serves agents through the invocation API, with background runs and crash recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server](https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides three agent servers: the AgentKit agent server and two legacy agent servers that earlier app templates use.

| Agent server | Package | Client API | Durable execution | Used by |
| --- | --- | --- | --- | --- |
| [AgentKit](#agentkit) (`DurableAgentServer`, recommended) | `databricks_agentkit`, in the `databricks-agentbricks` package | Invocation API at `/api/invocations`: synchronous, streaming, and background runs, with stream reconnection | A Runtime Store that `agentbricks deploy` provisions, plus crash recovery through a recovery handler | Projects that you create with the [Agent Bricks CLI](<../agent_bricks_cli/_index.md>) |
| `LongRunningAgentServer` (legacy) | `databricks_ai_bridge.long_running`, in the `databricks-ai-bridge[agent-server]` package | OpenAI Responses API at `/responses`, with background runs and stream resumption | Run state in a Lakebase database that you configure. After a crash, a new attempt continues the run from the interrupted attempt's event log. | The `agent-openai-advanced` and `agent-langgraph-advanced` [app templates](https://github.com/databricks/app-templates) |
| [MLflow `AgentServer`](https://mlflow.org/docs/latest/genai/serving/agent-server/) (legacy) | `mlflow.genai.agent_server`, in the `mlflow` package | OpenAI Responses API at `/responses`: synchronous and streaming runs | None | The base app templates, such as `agent-openai-agents-sdk` |

`LongRunningAgentServer` extends the MLflow `AgentServer`, and both serve agents that implement the MLflow `ResponsesAgent` interface. To deploy and maintain an agent that uses one of them, see [Run agents on Databricks Apps using the legacy agent server](<../author_agent/_index.md>). To query an agent on any of these servers, see [Query agents deployed on Azure Databricks](<../query_llms/_index.md>).

## Limitations

- You can't change the agent server of an existing deployment. To switch between `DurableAgentServer` and your own server, create a new project with the `agentbricks init --server` option that you want, and deploy it under a new name.
- Changing the `server` field in `agent.toml` doesn't convert existing server code into `DurableAgentServer`.
- Request-user authorization requires `server = "agentbricks"`.

## Additional resources

- [Agent Runtime](<../agent_runtime.md>)
- [Query agents deployed on Azure Databricks](<../query_llms/_index.md>)
- [Agent Bricks CLI](<../agent_bricks_cli/_index.md>)
