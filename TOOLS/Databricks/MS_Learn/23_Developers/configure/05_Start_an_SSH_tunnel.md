---
id: "TOOLS/Databricks/MS_Learn/23_Developers/configure/05_Start_an_SSH_tunnel"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure your Databricks project - Start an SSH tunnel

[← Sync your workspace folder with Databricks](<04_Sync_your_workspace_folder_with_Da.md>) · [Set up your Python environment and Databricks Connect →](<06_Set_up_your_Python_environment_and.md>) · section 5/6 of [Configure your Databricks project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Get information about configuring your project to connect to Databricks using the Databricks IDE extension.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

You can start an SSH tunnel from the Databricks IDE extension to open a remote development session on Azure Databricks compute. This allows you to edit files and run code directly against remote compute from within Visual Studio Code.

1. To start an SSH tunnel, click the **Start SSH Tunnel** button in the **SSH tunnel** view in the extension.
2. Next, select classic or serverless compute to connect to:

   - **Cluster**: The cluster picker shows only clusters that use dedicated (single-user) access mode. If you already have a single-user cluster selected in your local Visual Studio Code session, that cluster is pre-selected for the SSH connection.
   - **Serverless**: If you do not select a cluster, the tunnel connects to serverless compute by default.

When you start a tunnel, a new Visual Studio Code instance opens in the same IDE that you are currently using. The remote session opens your home folder (`users/username@databricks.com`) by default and automatically displays the specific file that you were actively editing. Authentication is pre-configured, so you do not need to sign in again to connect to the remote session.
