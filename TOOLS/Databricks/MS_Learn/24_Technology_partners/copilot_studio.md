---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/copilot_studio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/copilot-studio"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure Databricks data in Microsoft Copilot Studio

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/copilot-studio)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to build agents in Microsoft Copilot Studio using Databricks data as a knowledge source or by connecting Genie Agents as tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/copilot-studio](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/copilot-studio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to use your Azure Databricks data in Microsoft Copilot Studio after creating a connection. You can connect Genie Agents as tools or use your Azure Databricks data as a knowledge source to build custom agents.

## Prerequisites

Before you use Azure Databricks data in Copilot Studio, you must create a connection to Azure Databricks on Microsoft Power Platform. See [Create an Azure Databricks connection on Microsoft Power Platform](<setup.md>).

## Connect to Genie Agents in Copilot Studio

Important

Enable the **Managed MCP Servers** preview in your workspace. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).

Genie Agents are a Azure Databricks feature that allows business teams to interact with their data using natural language. For more information about setting up Genie Agents on Azure Databricks, see [Genie Agents](<../11_Genie/genie_agents.md>). Make sure to provide your Azure Databricks Genie Agent a clear name and description.

To add a Genie Agent as a tool in a Copilot Studio agent, do the following:

1. From the Copilot Studio sidebar, click **Agent**.
2. Select an existing agent or create a new agent by clicking **+ Create blank agent**.
3. Select your agent's model. Databricks recommends selecting Sonnet 4.5 as your agent's model.
4. Under **Instructions**, describe your agent's capabilities and how it should behave.

   - Databricks recommends including the following in the instructions: “Always continue polling the Genie Agent until you receive a response. Do not stop after a few seconds.” This prevents the integration from repeatedly sending a "still processing" message while the agent is polling the Genie Agent.
5. Under **Tools**, click **+ Add a Tool**.
6. Search for "Azure Databricks" or select **Model Context Protocol**.
7. Select **Azure Databricks Genie**, choose your connection to Azure Databricks next to **Connection**, and click **Add and configure**.
8. Configure the Azure Databricks Genie tool:

   1. Name the tool. A more descriptive tool name helps the Copilot Studio agent orchestrate requests.
   2. Under **Inputs**, enter the Genie Agent ID or select the Genie Agent from the dropdown menu.
   3. Save the tool.
   4. (Optional) Refresh the tools section in the configuration screen to confirm that the Genie Agent is connected.
9. In the upper-right, click **Settings**. Under the **Orchestration** section, click **Yes** to use AI orchestration for your agent's responses.
10. To publish your agent, click **Publish** in the upper-right side.
11. (Optional) Publish the Genie-enabled Copilot Studio agent to Microsoft Teams or Microsoft 365 to distribute Genie's insights to other users. To learn how to publish your agent, see [Microsoft's documentation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams).

You can add your agent to a Power App. To set up a Power App, see [Use your Azure Databricks data to build Power canvas apps](<usage/_index.md>). To add your Copilot Studio agent to a Power App, see [Microsoft's documentation](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/add-custom-copilot#connect-copilot-to-your-app).

To use the agent in your published app, open the published application, click the **Copilot** icon in the upper-right corner, and ask a question.

## Use Azure Databricks as a knowledge source in Copilot Studio

To add your Azure Databricks data as a knowledge source to a Copilot Studio agent, do the following:

1. From the Copilot Studio sidebar, click **Agent**.
2. Select an existing agent or create a new agent by clicking **+ New agent**.

   - Describe the agent by inputting a message and then click **Create**.
   - Or, click **Skip** to manually specify the agent’s information.
3. On the **Knowledge** tab, click **+ Knowledge**.
4. Click **Advanced**.
5. Click **Azure Databricks** as the knowledge source.
6. Enter the catalog name your data is in.
7. Click **Connect**.
8. Select the tables you want your agent to use as a knowledge source and click **Add**.
