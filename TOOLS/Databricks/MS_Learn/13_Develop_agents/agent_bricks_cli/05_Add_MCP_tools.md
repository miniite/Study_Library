---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_bricks_cli/05_Add_MCP_tools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Bricks CLI - Add MCP tools

[← Bring an existing agent](<04_Bring_an_existing_agent.md>) · [`agent.toml` reference →](<06_agent_toml_reference.md>) · section 5/6 of [Agent Bricks CLI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Build and deploy custom code agents on Databricks with the Agent Bricks CLI (agentbricks): managed memory, sessions, tools, and tracing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-bricks-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you build your agent with the [Agent Bricks CLI](<_index.md>), add a built-in `system.ai` MCP Service to your project with `agentbricks tools add mcp`. The command checks that the service exists in your workspace and records the tool in `agent.toml`. The agent connects to the tool at runtime, so you don't write any connection code.

To list the MCP Services that you can add, run the following command:

```bash
agentbricks tools list --kind mcp
```

The following examples add common built-in services:

```bash
# Answer analytics questions across your workspace with Genie One.
agentbricks tools add mcp system.ai.genie_one_mcp

# Run SQL on a SQL warehouse.
agentbricks tools add mcp system.ai.dbsql

# Connect to third-party applications.
agentbricks tools add mcp system.ai.slack
agentbricks tools add mcp system.ai.github
```

By default, a tool runs with the permissions of the user who sent the request to your agent. To run it as the app's service principal instead, add `--auth app`. For Google Drive, Gmail, Google Calendar, and Microsoft 365, each user completes a one-time OAuth login before the first call. See [Connected applications](<../../12_Unity_Gateway/built_in_mcp_services/_index.md>).

To review or remove tools, run `agentbricks tools list` or `agentbricks tools remove mcp <service>`.

For other tools, see the following pages:

- All built-in services and what they do: [Databricks-provided MCPs](<../../12_Unity_Gateway/built_in_mcp_services/_index.md>).
- Your own external MCP servers: [External MCP servers](<../../12_Unity_Gateway/register_mcp_service.md>).
- Unity Catalog functions as tools: [Create agent tools using Unity Catalog functions](<../create_custom_tool/_index.md>).
- A single curated Genie Agent: [Genie Agent MCP server](<../../12_Unity_Gateway/genie_agent.md>).
