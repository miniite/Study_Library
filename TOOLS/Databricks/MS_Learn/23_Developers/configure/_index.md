---
id: "TOOLS/Databricks/MS_Learn/23_Developers/configure"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure your Databricks project

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure)

<!-- explainer:start -->
> **From Microsoft Learn** - Get information about configuring your project to connect to Databricks using the Databricks IDE extension.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks IDE extension offers a **Configuration** view within the extension that allows you to easily configure and update settings for your Databricks project. These features include local folder settings, AI tools installation, a target workspace deployment selector, easy configuration of authentication and compute, workspace folder sync, and simple steps for activating the Python virtual environment necessary for debugging.

The **Configuration** view within the Databricks IDE extension is available once you have created or migrated a project to a Databricks project. See [Create a new Databricks project](<../vscode_ext.md#create-project>).

Note

Earlier versions of the Databricks IDE extension defined configuration settings in a project JSON file and environment variables were set in the terminal. In the release version, project and environment configuration is found in the `databricks.yml` and `databricks.env` files.

If your project is a [Databricks Asset Bundle](<../bundles_ac2b9f.md>), the Databricks extention UI also provides a **Bundle Resource Explorer** and a **Bundle Variables View** to manage your bundle resources and variables. See [Bundle and explorer features](<../bundles.md>).

## Sections (read in order)

1. [Set the local folder + Install and use AI tools](<01_Set_the_local_folder_Install_and_u.md>)
2. [Change the target deployment workspace](<02_Change_the_target_deployment_works.md>)
3. [Select compute for running code and jobs](<03_Select_compute_for_running_code_an.md>)
4. [Sync your workspace folder with Databricks](<04_Sync_your_workspace_folder_with_Da.md>)
5. [Start an SSH tunnel](<05_Start_an_SSH_tunnel.md>)
6. [Set up your Python environment and Databricks Connect](<06_Set_up_your_Python_environment_and.md>)
