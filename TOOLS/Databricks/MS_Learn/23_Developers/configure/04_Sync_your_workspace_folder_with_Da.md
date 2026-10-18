---
id: "TOOLS/Databricks/MS_Learn/23_Developers/configure/04_Sync_your_workspace_folder_with_Da"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure your Databricks project - Sync your workspace folder with Databricks

[← Select compute for running code and jobs](<03_Select_compute_for_running_code_an.md>) · [Start an SSH tunnel →](<05_Start_an_SSH_tunnel.md>) · section 4/6 of [Configure your Databricks project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Get information about configuring your project to connect to Databricks using the Databricks IDE extension.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can sync the remote Databricks workspace folder associated with your Databricks project by clicking the sync icon (**Start synchronization**) associated with **Remote Folder** in the **Configuration** view of the Databricks extension.

Note

The Databricks IDE extension works only with workspace directories that it creates. You cannot use an existing workspace directory in your project unless it was created by the extension.

To navigate to the workspace view in Databricks, click the external link icon (**Open link externally**) icon associated with **Remote Folder**.

The extension determines the Azure Databricks workspace folder to use based on the `file_path` setting in the `workspace` mapping of the project's associated bundle configuration. See [workspace](<../reference_7081ff/14_workspace.md#workspace>).

Note

The Databricks IDE extension only performs one-way, automatic synchronization of file changes from your local Visual Studio Code project to the related workspace folder in your remote Azure Databricks workspace. The files in this remote workspace directory are intended to be transient. Do not initiate changes to these files from within your remote workspace, as these changes will not be synchronized back to your local project.

For usage details on the workspace directory sync feature for earlier versions of the Databricks IDE extension, see [Select a workspace directory for the Databricks IDE extension](https://learn.microsoft.com/en-us/azure/databricks/archive/dev-tools/workspace-dir).
