---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_llms"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/query-llms"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query agents deployed on Azure Databricks

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/query-llms)

<!-- explainer:start -->
> **From Microsoft Learn** - Query agents on Databricks: DurableAgentServer agents through the invocation API, legacy AgentServer agents through the Responses API, and Model Serving agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/query-llms](https://learn.microsoft.com/en-us/azure/databricks/agents/query-llms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

How you query an agent depends on the agent server that serves it. Find your agent in the following table, then follow the matching section. To learn about agent servers, see [Agent Server](<../agent_server/_index.md>).

| Your agent | Hosted on | How to query |
| --- | --- | --- |
| [Uses `DurableAgentServer`](#durable-agent-server) | Agent Runtime on Databricks Apps | Invocation API at `/api/invocations` |
| [Uses the MLflow `AgentServer` or `LongRunningAgentServer`](#agentserver) (legacy) | Databricks Apps | Databricks OpenAI client or the OpenAI Responses API at `/responses` |
| [Deployed to Model Serving](#model-serving) (legacy) | Model Serving endpoint | Databricks OpenAI client, REST API, `ai_query`, or AI Playground |

Agents hosted on Databricks Apps require a [Databricks OAuth token](<../../23_Developers/oauth_u2m/_index.md>). Personal access tokens don't work for Databricks Apps. To generate OAuth tokens from a script, a service principal, another app, or a notebook, see [Connect to an API Databricks app using token authentication](<../../19_Apps/connect_local/_index.md>).

## Sections (read in order)

1. [Query an agent that uses `DurableAgentServer`](<01_Query_an_agent_that_uses_DurableAg.md>)
2. [Query an agent that uses the legacy MLflow `AgentServer`](<02_Query_an_agent_that_uses_the_legac.md>)
3. [Query a legacy agent on Model Serving](<03_Query_a_legacy_agent_on_Model_Serv.md>)
