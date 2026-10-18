---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/concepts/03_How_Agent_Bricks_addresses_these_c"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Agent Bricks? - How Agent Bricks addresses these challenges

[← Challenges of building agents in production](<02_Challenges_of_building_agents_in_p.md>) · [Agent development lifecycle →](<04_Agent_development_lifecycle.md>) · section 3/5 of [What is Agent Bricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Agent Bricks is the Databricks agent developer platform. Learn the components of an agent and how Agent Bricks deploys, connects, observes, and governs them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/](https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Agent Bricks provides a managed building block for each layer of the stack. The components share one identity and governance model and work together, but you can also use each one on its own. You keep your framework, harness, and model choices.

![Agent Bricks platform: your agent runs on Agent Runtime with durable execution and crash recovery. Unity Gateway connects it to frontier and open-weight models and governs its MCP servers and skills, Sandbox runs code in isolation, MCP servers provide tools, managed memory stores context on Lakebase, and MLflow provides tracing and evaluation.](<../../_media/agent_bricks_platform_537ba9_109868.svg>)

| Challenge | Agent Bricks components |
| --- | --- |
| Model access | [Unity Gateway](<../../12_Unity_Gateway/unity_gateway.md>) and [Foundation Model APIs](<../../12_Unity_Gateway/foundation_model_apis.md>) |
| Compute | [Agent Server](<../agent_server/_index.md>) (`DurableAgentServer`), [Agent Runtime](<../agent_runtime.md>), and Databricks Sandbox |
| Context | [Agent memory](<../managed_memory/_index.md>) and [agent sessions](<../managed_sessions/_index.md>), [MCP servers and agent tools](<../../12_Unity_Gateway/mcp_tools.md>), [AI Search](<../ai_search/_index.md>), and [Genie Agents](<../../11_Genie/genie_agents.md>) |
| Quality | [MLflow tracing, evaluation, and monitoring](<../agent_observability_and_quality.md>) |
| Governance and control | [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) and [Unity Gateway](<../../27_Unity_Catalog/ai_governance.md>) policies, plus support for any framework, harness, and model |

### Get started with the Agent Bricks CLI

The [Agent Bricks CLI](<../agent_bricks_cli/_index.md>) provides a guided path from an empty directory to a deployed agent. It scaffolds a project from a framework template, runs the agent locally, and deploys it with model access, memory, sessions, tools, and tracing already configured. A declarative `agent.toml` file records the managed resources the agent depends on. To build your first agent, see [Agent Bricks quickstart](<../quickstart.md>).

### Models

[Unity Gateway](<../../12_Unity_Gateway/unity_gateway.md>) gives your agent one API for frontier and open models, including models that Azure Databricks hosts through [Foundation Model APIs](<../../12_Unity_Gateway/foundation_model_apis.md>) and models from external providers. You can switch models without changing agent code. Unity Gateway also governs the MCP servers and [skills](<../../12_Unity_Gateway/uc_skills.md>) that your agents use, and applies rate limits, guardrails, and usage tracking to the requests that pass through it.

### Compute

- **Agent server**: [`DurableAgentServer`](<../agent_server/_index.md>) wraps your agent loop and serves the invocation API, with synchronous, streaming, and background requests, persistent run state, and crash recovery. Agents that you create with the [Agent Bricks CLI](<../agent_bricks_cli/_index.md>) use it by default.
- **Agent runtime**: [Agent Runtime](<../agent_runtime.md>) runs the agent server on Databricks Apps at a stable, authenticated endpoint. `agentbricks deploy` provisions the resources that your agent needs and grants it access to them. To query a deployed agent, see [Query agents deployed on Azure Databricks](<../query_llms/_index.md>).

- **Databricks Sandbox**: [Databricks Sandbox](<../sandbox.md>) is a tool that your agent calls to run the code it writes in an isolated environment, with scoped access to your governed data.

To learn how these layers fit together, see [Deploy agents on Azure Databricks](<../deploy.md>).

### Context

- **Managed memory and sessions**: Sessions store the state of one conversation or task, and memory stores the facts and preferences that an agent recalls in later conversations. Both are managed stores backed by Lakebase that work with any framework. See [Agent memory and sessions](<../stateful_agents.md>).
- **Combined business context with Genie One**: The [Genie One MCP server](<../../12_Unity_Gateway/genie_mcp.md>) gives your agent your organization's combined business context. The agent asks a question in natural language, and Genie answers it across your governed data, using Genie Ontology to resolve business terms, metric definitions, and table relationships. Unity Catalog permissions apply, so the agent can only query data that it's allowed to access. To add it to an Agent Bricks CLI project, run `agentbricks tools add genie-one`.
- **Tools and MCP servers**: Connect agents to Azure Databricks-managed MCP servers for Genie Agents, AI Search, Unity Catalog functions, and SQL, or to custom and external MCP servers. See [MCPs](<../../12_Unity_Gateway/mcp_tools.md>).
- **AI Search**: Retrieve relevant unstructured content with [Databricks AI Search](<../ai_search/_index.md>), including for retrieval-augmented generation (RAG) applications.
- **Business data**: Ground agents in the tables, files, and [Genie Agents](<../../11_Genie/genie_agents.md>) that your organization already governs in Unity Catalog.

### Observability and quality

Azure Databricks-managed MLflow provides tracing, evaluation, and monitoring for agents. [MLflow Tracing](<../overview.md>) records each step that an agent takes, in development and in production. [Evaluation](<../eval_monitor.md>) uses built-in LLM judges, custom scorers, and expert feedback to measure quality, and production monitoring catches regressions. You can store traces in Unity Catalog and analyze them at scale. See [What is agent observability and quality?](<../agent_observability_and_quality.md>).

### Governance and control

- **Unified governance**: [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) governs the data, tools, models, and agents that your agents use, with permissions and lineage.
- **Policies on models, MCP servers, and skills**: [Unity Gateway](<../../27_Unity_Catalog/ai_governance.md>) governs access to models, MCP servers, and skills, and enforces guardrails, rate limits, and usage tracking on the calls that it routes.
- **Choice**: Use any framework or harness and any model, and switch models without rewriting your agent.
