---
id: "TOOLS/Databricks/MS_Learn/23_Developers/configure/01_Set_the_local_folder_Install_and_u"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure your Databricks project - Set the local folder + Install and use AI tools

[← overview](<_index.md>) · [Change the target deployment workspace →](<02_Change_the_target_deployment_works.md>) · section 1/6 of [Configure your Databricks project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Get information about configuring your project to connect to Databricks using the Databricks IDE extension.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Set the local folder

To select a different local folder for your Databricks project, click the gear icon associated with the **Local Folder** entry in the **Configuration** view.

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The **AI tools** section of the **Configuration** view enables you to install AI tools so that your coding agents work effectively with Azure Databricks. The extension checks whether AI tools are installed at the global or project scope, including installations that you performed through the Azure Databricks CLI, and updates the displayed status. For more information about AI tools, see [Agent skills for AI coding assistants](https://learn.microsoft.com/en-us/azure/databricks/agent-skills/) and [`aitools` command group](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/aitools-commands).

To install AI tools:

1. In the **Configuration** view of the extension, click **Install AI tools**.
2. Follow the prompts to select a scope and tools to complete the installation.

When AI tools are installed, a green robot icon appears next to **AI tools**. AI tools automatically update to the latest version.

![Databricks extension AI tools](<../../_media/ai_tools_3e34ae_3064e7.png>)

To uninstall AI tools, right-click **AI tools** and select **Uninstall AI tools**.
