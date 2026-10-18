---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/microsoft_foundry"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/microsoft-foundry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure Databricks Genie in Microsoft Foundry

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/microsoft-foundry)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to add an Azure Databricks Genie Model Context Protocol (MCP) server as a tool in Microsoft Foundry.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/microsoft-foundry](https://learn.microsoft.com/en-us/azure/databricks/integrations/microsoft-foundry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This page explains how to add an Azure Databricks Genie Model Context Protocol (MCP) server as a tool in Microsoft Foundry, allowing your agents to connect and use the insights of Genie Agents. The Genie MCP server on Azure Databricks invokes Genie as an MCP tool and works out of the box. To learn more, see [Genie Agent MCP server](<../12_Unity_Gateway/genie_agent.md>) and [Genie Agents](<../11_Genie/genie_agents.md>).

## Prerequisites

- Enable the **Managed MCP Servers** preview in your workspace. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).
- You have a Genie Agent set up. See [Create and manage a Genie Agent](<../11_Genie/set_up/_index.md>).
- A custom OAuth application is registered for your Azure Databricks account. See [Enable custom OAuth applications using the Azure Databricks UI](<enable_disable_oauth.md#enable-custom-app-ui>).

## Step 1: Add Azure Databricks Genie as a tool

To add your Genie MCP server as a tool:

1. In Microsoft Foundry, click **Tools** on the sidebar.
2. Search for and select **Azure Databricks Genie**.
3. Click **Connect** in the upper-right.
4. Enter your credentials:

   - **Name**: Name your tool.
   - **Remote MCP Server endpoint**: Enter the Azure Databricks MCP server endpoint of the Genie space you want to connect to.
   - **Authentication**: Automatically set to **OAuth identity passthrough**. See [Prerequisites](#prereqs) for setting up a custom OAuth application.
     - **Client ID**: The client ID of your Azure Databricks custom OAuth application.
     - **Client secret**: The client secret, if applicable.
     - **Token URL**: The token endpoint for your custom OAuth application.
     - **Auth URL**: The authorization endpoint for your custom OAuth application.
     - **Refresh URL**: The token refresh endpoint for your custom OAuth application.
5. Click **Connect**.

## Step 2: Connect the Azure Databricks Genie MCP server to an agent

After you've connected to your Genie MCP server, use it in a Microsoft Foundry agent:

1. From your connected Genie MCP server, click **Use in an agent** in the upper-right.
2. Enter a message for your agent.
3. Click **Open consent** from the agent's response to complete the setup process.
4. Sign in to Azure Databricks when prompted.
5. Click **Approve** to allow the agent to call Azure Databricks Genie.

## Additional resources

- [Azure AI Foundry documentation on tools](https://learn.microsoft.com/en-us/azure/ai-foundry/agents/how-to/tools/overview)
- [Azure AI Foundry documentation on connecting to MCP servers](https://learn.microsoft.com/en-us/azure/ai-foundry/agents/how-to/tools/model-context-protocol)
