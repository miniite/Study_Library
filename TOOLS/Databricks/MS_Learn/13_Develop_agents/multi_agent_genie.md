---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/multi_agent_genie"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/multi-agent-genie"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Genie in multi-agent systems (Model Serving)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/multi-agent-genie)

<!-- explainer:start -->
> **From Microsoft Learn** - Create a multi-agent system using Genie and LangGraph.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/multi-agent-genie](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/multi-agent-genie); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Important

For new agents, Databricks recommends the [Agent Bricks CLI](<agent_bricks_cli/_index.md>). The CLI deploys your agent with the [Agent Bricks agent server](<agent_server/_index.md>) on [Agent Runtime](<agent_runtime.md>). See [Deploy agents on Azure Databricks](<deploy.md>). To move an existing agent from Model Serving to Databricks Apps, see [Migrate an agent from Model Serving to Databricks Apps](<migrate_agent_to_apps/_index.md>).

This page describes Genie agent systems and shows how to create a multi-agent system using Custom Agents and [Genie Agents](<../11_Genie/genie_agents.md>).

## Requirements

- You must have a Genie Agent set up. See [Create and manage a Genie Agent](<../11_Genie/set_up/_index.md>).

## Benefits of Genie agents

Multi-agent systems consist of multiple agents working together, each with specialized capabilities. A Genie agent allows users to use natural language to query structured data.

Custom Agents allow agents to share answers as context for each other. So users can get answers that pull from multiple sources. You could have an already-deployed RAG agent that queries an unstructured document corpus and combine it with a Genie agent that queries a database of records.

Multi-agent systems typically consist of a supervisor agent that directs and manages context for specialized worker agents.

![Multi-agent framework consisting of a supervisor and specialized agents.](<../_media/multi_agent_framework_fb902e_f67f21.png>)

## Example notebooks: Multi-agent system with Genie

The following notebooks show you how to create a multi-agent system that orchestrates these types of agents:

- Genie Agents
- Agents deployed to Model Serving
- UC function-calling agents using built-in code.

#### Multi-agent using Genie and LangGraph

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/langgraph-multiagent-genie.html)

#### Multi-agent using Genie and DSPy

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/dspy/dspy-multiagent-genie.html)

## Access Genie Agents with on-behalf-of-user authorization

On-behalf-of-user authorization allows an agent system to access a Genie Agent and its underlying resources with agent end user's permissions.

See [On-behalf-of-user authentication](<agent_authentication_model_serving/04_On_behalf_of_user_authentication.md#on-behalf-of-user-authentication>) for more information on how to set up on-behalf-of-user authorization with Genie Agents.
