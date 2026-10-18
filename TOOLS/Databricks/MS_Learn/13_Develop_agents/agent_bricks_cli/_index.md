---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_bricks_cli"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Bricks CLI

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli)

<!-- explainer:start -->
> **From Microsoft Learn** - Build and deploy custom code agents on Databricks with the Agent Bricks CLI (agentbricks): managed memory, sessions, tools, and tracing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). No workspace setting is required to enable it. Install the Agent Bricks CLI to get started.

The Agent Bricks CLI (`databricks-agentbricks`) is a Azure Databricks command-line tool for developers who build and deploy custom agents in code.

The Agent Bricks CLI is a code-first path for building custom agents from the terminal. The Agent Bricks CLI scaffolds a project using a built-in framework based on Databricks best practices. It can then run the project locally for testing and deploy it to the Azure Databricks agent runtime. The CLI enables you to go from an empty directory to a deployed agent without wiring up runtime, tools, memory, and managed resources by hand. For other ways to build custom agents, including the app-based workflow, see [Run agents on Databricks Apps using the legacy agent server](<../author_agent/_index.md>).

## Sections (read in order)

1. [Prerequisites + The Agent Bricks CLI lifecycle](<01_Prerequisites_The_Agent_Bricks_CLI.md>)
2. [Agent Bricks CLI capabilities](<02_Agent_Bricks_CLI_capabilities.md>)
3. [Create a new agent](<03_Create_a_new_agent.md>)
4. [Bring an existing agent](<04_Bring_an_existing_agent.md>)
5. [Add MCP tools](<05_Add_MCP_tools.md>)
6. [`agent.toml` reference](<06_agent_toml_reference.md>)
