---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/use_mcp_tools/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use MCP tools in a Python agent - Prerequisites

[← overview](<_index.md>) · [Step 2: Connect to your server →](<02_Step_2_Connect_to_your_server.md>) · section 1/4 of [Use MCP tools in a Python agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Use MCP tools from a Python agent with LangGraph, the OpenAI Agents SDK, or the OpenAI client. Sign in, discover tools, and make a first call.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Python 3.12 on your computer.
- Your server's MCP URL. If someone shared an MCP with you, they must [grant you access](<../../12_Unity_Gateway/govern_mcp_service/_index.md>). Complete the [provider login](<../../12_Unity_Gateway/register_mcp_service.md#authenticate>) if it uses per-user OAuth. For a server on Databricks Apps, you need **CAN USE** on the app.
- Access to a Azure Databricks [model endpoint that supports tool calling](<../../12_Unity_Gateway/function_calling/_index.md>). The example uses `databricks-claude-sonnet-4-5`. Replace it with an endpoint available in your workspace.

To use `system.ai.dbsql`, `system.ai.sandbox`, or `system.ai.web_search`, an account admin must enable the **Unity Gateway** beta from the account console **Previews** page. See [Manage account previews](<../../25_Administration/manage_previews.md#account>).

For identity choices and connectivity requirements, see [Authentication and network access](<../../12_Unity_Gateway/authentication_networking.md#authentication-and-security>).

## Step 1: Install and sign in

1. If you haven't installed the Databricks CLI, run this command on macOS or Linux:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/databricks/setup-cli/main/install.sh | sh
   ```

   For Windows or other installation methods, see [Install the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).
2. Sign in to your workspace:

   ```bash
   databricks auth login --host https://<workspace-hostname> --profile DEFAULT
   ```
3. Install the Python libraries:

   ```bash
   pip install --upgrade databricks-mcp databricks-sdk "mcp>=1.24,<2"
   ```

The examples use MCP Python 1.x, which is compatible with the agent frameworks below.
