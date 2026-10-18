---
id: "TOOLS/Databricks/MS_Learn/23_Developers/configure/02_Change_the_target_deployment_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure your Databricks project - Change the target deployment workspace

[← Set the local folder + Install and use AI tools](<01_Set_the_local_folder_Install_and_u.md>) · [Select compute for running code and jobs →](<03_Select_compute_for_running_code_an.md>) · section 2/6 of [Configure your Databricks project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Get information about configuring your project to connect to Databricks using the Databricks IDE extension.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To select or switch the deployment target for your Databricks project (for example, to switch from a `dev` target to a `prod` target):

1. In the **Configuration** view of the Databricks extension, click the gear icon (**Select a Databricks Asset Bundle target**) associated with **Target**.

   ![Select a bundle target](<../../_media/select_target_bb25ce_8f7e7a.png>)
2. In the **Command Palette**, select the desired deployment target.

Once a target is configured, the **Host** and deployment **Mode** is displayed. For information about Declarative Automation Bundles deployment modes, see [Declarative Automation Bundles deployment modes](<../deployment_modes.md>).

The workspace host can be changed by modifying the target `workspace` setting in the `databricks.yml` configuration file associated with the project. See [targets](<../reference_7081ff/12_targets.md#targets>).

Note

The following Databricks IDE extension features are only available when the target deployment mode is development:

- Use the attached development cluster for bundle jobs
- Sync workspace folder files
- Select an interactive development cluster

## Configure the Databricks profile for the project

When you [create](<../vscode_ext.md#create-project>) a Databricks project or [convert](<../vscode_ext.md#convert-project>) a project to be a Databricks project, you configure a profile that includes authentication settings used to connect to Databricks. If you want to change the authentication profile used, click the gear icon associated with **AuthType** in the **Configuration** view.

For more information Databricks IDE extension authentication, see [Set up authorization for the Databricks IDE extension](<../authentication.md>).
