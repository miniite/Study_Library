---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_bricks_cli/02_Agent_Bricks_CLI_capabilities"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Bricks CLI - Agent Bricks CLI capabilities

[← Prerequisites + The Agent Bricks CLI lifecycle](<01_Prerequisites_The_Agent_Bricks_CLI.md>) · [Create a new agent →](<03_Create_a_new_agent.md>) · section 2/6 of [Agent Bricks CLI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Build and deploy custom code agents on Databricks with the Agent Bricks CLI (agentbricks): managed memory, sessions, tools, and tracing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Capability | Description |
| --- | --- |
| Model access | The Agent Bricks CLI automatically provisions model access so your agent can call a Azure Databricks-served model without managing credentials or endpoints. See [Databricks Foundation Model APIs](<../../12_Unity_Gateway/foundation_model_apis.md>). |
| Managed memory | Long-term memories that an agent can write and search, partitioned by actor and backed by managed stores. Use memory to persist facts and preferences across sessions, and use `agentbricks memory pipeline` to distill memories from a session store. See [Agent memory](<../managed_memory/_index.md>) and [Agent memory pipelines](<../memory_pipelines/_index.md>). |
| Managed sessions | Conversation transcripts held in managed session stores and partitioned by actor, with support for forking sessions into independent copies. See [Agent sessions](<../managed_sessions/_index.md>). |
| Tools | Azure Databricks-managed capabilities declared in `agent.toml`: a downscoped Unity Catalog sandbox, a Azure Databricks-managed MCP service, or a Unity Catalog function. Custom Python tools are written directly in the project code. See [MCPs](<../../12_Unity_Gateway/mcp_tools.md>). |
| Tracing | MLflow tracing that is on by default, routing each run's traces to a per-project MLflow experiment for debugging and monitoring. See [Tracing overview](<../overview.md>). |
| Deployment | Deploys an agent to the Azure Databricks agent runtime, grants the agent's service principal access to bound stores, and manages the deployment lifecycle. |
