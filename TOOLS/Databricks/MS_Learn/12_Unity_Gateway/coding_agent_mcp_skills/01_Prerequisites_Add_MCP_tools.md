---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_mcp_skills/01_Prerequisites_Add_MCP_tools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-mcp-skills"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Add tools and skills - Prerequisites + Add MCP tools

[← overview](<_index.md>) · [Other MCP clients →](<02_Other_MCP_clients.md>) · section 1/3 of [Add tools and skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Add governed MCP servers and Unity Gateway skills to your coding agent with the Unity Gateway CLI, or configure them manually.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-mcp-skills](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-mcp-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

[Install and configure `ug`](<../coding_agent_quickstart.md>). You need access to the MCP servers or skills you want to use, including any underlying data and services.

You need an installed, configured [MCP-capable agent](<../coding_agent_supported_agents.md>), including for skill downloads. MCP connections apply to all your configured agents that support MCP.

For skills, your admin must enable the Beta feature. See [Govern skills](<../govern_skills.md>).

After changing your setup, restart your agent with its usual `ug` command.

To use `system.ai.dbsql`, `system.ai.sandbox`, or `system.ai.web_search`, an account admin must enable the **Unity Gateway** beta from the account console **Previews** page. See [Manage account previews](<../../25_Administration/manage_previews.md#account>).

### Choose MCP servers

```bash
ug mcp add
```

Sign in if prompted, then choose servers in the picker. Type to filter, press **Space** to select, and **Enter** to confirm.

Existing connections are kept. In your agent, ask it to use a tool by describing the task.

### Choose MCP servers by name

To add MCP servers by name, use their full Unity Catalog names (`<catalog>.<schema>.<server-name>`):

```bash
ug mcp add --names system.ai.github,system.ai.slack
```

To add every MCP server in a schema:

```bash
ug mcp add --location "<catalog>.<schema>"
```

### Add other Azure Databricks MCP servers

For resources outside the MCP server picker, use a selector with `--names`:

| Resource | Selector |
| --- | --- |
| AI Search indexes in a schema (legacy) | `vector-search:<catalog>.<schema>` |
| Unity Catalog functions in a schema (legacy) | `uc-functions:<catalog>.<schema>` |
| Genie Agent | `genie-space:<space-id>` |
| MCP server hosted in a Azure Databricks app | `app:<app-name>` |

The AI Search and Unity Catalog functions selectors connect to [legacy workspace MCP endpoints](<../built_in_mcp_services/03_Legacy_workspace_endpoints.md#legacy-workspace-endpoints>). For new integrations, see the [recommended approaches](<../built_in_mcp_services/_index.md>). The Genie Agent selector connects to the [Genie Agent MCP server](<../genie_agent.md>), which requires a workspace administrator to [enable Managed MCP Servers](<../genie_agent.md#prerequisites>).

For example, connect an existing Genie Agent:

```bash
ug mcp add --names "genie-space:<space-id>"
```

Replace `<space-id>` with the Genie space ID.

### Check and remove connections

List the MCP servers configured by `ug`:

```bash
ug mcp list
```

To remove connections you added:

```bash
ug mcp remove
```

Select the servers to remove and press **Enter**. Each selected connection is removed from all agents where you added it. The MCP server itself remains available in the workspace.
