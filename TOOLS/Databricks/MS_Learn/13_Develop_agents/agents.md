---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agents"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop agents on Azure Databricks

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/)

<!-- explainer:start -->
> **From Microsoft Learn** - Develop custom agents on Databricks with Agent Bricks: deploy them on Agent Runtime, add memory and tools, and query, trace, evaluate, and govern them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/](https://learn.microsoft.com/en-us/azure/databricks/agents/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Agent Bricks is the Azure Databricks agent developer platform. Use it to build and deploy the agents that power your agentic products and workflows.

Agent Bricks supports the core workflows for building a production agent:

- **Deploy your agent**: [Agent Runtime](<agent_runtime.md>) hosts agents built with any framework or harness, stateful or stateless, and [AgentKit](<agent_server/_index.md>) adds durable execution so that runs survive restarts and crashes.
- **Run code safely**: Agents run the code they write in [Databricks Sandbox](<sandbox.md>), an isolated environment whose home directory persists across sessions.
- **Enrich your agent's context**: [Agent memory and sessions](<stateful_agents.md>) let your agent recall what it learned in earlier conversations, so it can personalize responses and reduce token costs.
- **Debug and test your agent**: [MLflow Tracing](<overview.md>) records each step that your agent takes, and you can store and govern traces at scale in Unity Catalog.

The [Agent Bricks CLI](<agent_bricks_cli/_index.md>) scaffolds agent code that connects to these services. You can iterate locally, including with coding agents, and then deploy your agent.

## Get started

Learn what Agent Bricks provides and build your first agent.

| Guide | Description |
| --- | --- |
| [Agent Bricks quickstart](<quickstart.md>) | Build and deploy your first agent with the Agent Bricks CLI. |
| [What is Agent Bricks?](<concepts/_index.md>) | Learn the components of an agent and how Agent Bricks supports each one. |
| [Agent Bricks CLI](<agent_bricks_cli/_index.md>) | Create, run, and deploy agents from the command line, or bring an existing agent. |

## Connect to models

| Guide | Description |
| --- | --- |
| [Connect to models](<../12_Unity_Gateway/query_model_services.md>) | Call frontier and open models through Unity Gateway with one API, and switch models without changing agent code. |

## Add agent context

Enrich your agent's context with memory, tools, and your organization's data.

| Guide | Description |
| --- | --- |
| [Agent memory and sessions](<stateful_agents.md>) | Store conversation state and long-term memory in managed stores backed by Lakebase. |
| [MCP servers and agent tools](<../12_Unity_Gateway/mcp_tools.md>) | Connect agents to Azure Databricks-managed, custom, and external MCP servers and tools. |
| [Genie One MCP server](<../12_Unity_Gateway/genie_mcp.md>) | Enrich agents with your organization's combined business context through natural-language questions over governed data. |
| [AI Search](<ai_search/_index.md>) | Retrieve relevant text and unstructured data from a managed AI Search index. |

## Deploy your agent

Run your agent with an agent server on managed compute.

| Guide | Description |
| --- | --- |
| [Deploy agents on Azure Databricks](<deploy.md>) | Learn the agent compute stack: framework or harness, agent server, and agent runtime. |
| [Agent Server](<agent_server/_index.md>) | Serve your agent with `DurableAgentServer`: synchronous, streaming, and background runs, with crash recovery. |
| [Agent Runtime](<agent_runtime.md>) | Deploy and manage agents on Azure Databricks-hosted compute. |
| [Databricks Sandbox](<sandbox.md>) | Give agents an isolated environment to run the code they write, with scoped access to governed data. |

## Query your agent

| Guide | Description |
| --- | --- |
| [Query agents deployed on Azure Databricks](<query_llms/_index.md>) | Send requests to deployed agents through the invocation API, the Responses API, or SQL. |

## Agent observability and quality

Trace, evaluate, and monitor agents in development and production.

| Guide | Description |
| --- | --- |
| [Agent observability and quality](<agent_observability_and_quality.md>) | Learn how MLflow traces, evaluates, and monitors agents. |
| [MLflow Tracing](<overview.md>) | Record each step that an agent takes to debug and improve it. |
| [Evaluate and improve](<eval_monitor.md>) | Measure agent quality with LLM judges, custom scorers, and expert feedback. |

## Govern your agents

| Guide | Description |
| --- | --- |
| [Unity Gateway](<../12_Unity_Gateway/unity_gateway.md>) | Govern access to models, MCP servers, and skills, with guardrails, rate limits, and usage tracking. |

## Transform unstructured data

| Guide | Description |
| --- | --- |
| [AI Functions](<ai_functions/_index.md>) | Apply AI models to your data from SQL to classify, extract, summarize, and parse documents. |
