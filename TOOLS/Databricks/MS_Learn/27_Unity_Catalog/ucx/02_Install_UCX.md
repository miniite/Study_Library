---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/ucx/02_Install_UCX"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use the UCX utilities to upgrade your workspace to Unity Catalog - Install UCX

[← Requirements](<01_Requirements.md>) · [Step 1. Run the assessment workflow →](<03_Step_1_Run_the_assessment_workflow.md>) · section 2/6 of [Use the UCX utilities to upgrade your workspace to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn about UCX, the Databricks Labs project that helps you upgrade your non-Unity-Catalog workspace to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To install UCX, use the Databricks CLI:

```bash
databricks labs install ucx
```

You are prompted to select the following:

1. The Databricks configuration profile for the workspace that you want to upgrade. The configuration file must also include a configuration profile for the workspace's parent Databricks account.
2. A name for the inventory database that will be used to store the output of the migration workflows. Typically it's fine to select the default, which is `ucx`.
3. A SQL warehouse to run the installation process on.
4. A list of workspace-local groups you want to migrate to account-level groups. If you leave this as the default (`<ALL>`), any existing account-level group whose name matches a workspace-local group will be treated as the replacement for that workspace-local group and will inherit all of its workspace permissions when you run the [group migration workflow](#group) after installation.

   You do have the opportunity to modify the workspace-group-to-account-group mapping after you run the installer and before you run group migration. See [Group Name Conflict Resolution](https://github.comthat/databrickslabs/ucx/blob/main/docs/group_name_conflict.md) in the UCX repo.
5. If you have an external Hive metastore, such as AWS Glue, you have the option to connect to it or not. See [External Hive Metastore Integration](https://github.com/databrickslabs/ucx/blob/main/docs/external_hms_glue.md) in the databrickslabs/ucx repo.
6. Whether to open the generated README notebook.

When the installation is done, it deploys a README notebook, dashboards, databases, libraries, jobs, and other assets in your workspace.

For more information, see the [installation instructions in the project readme](https://github.com/databrickslabs/ucx#install-ucx). You can also [install UCX on all of the workspaces in your Databricks account](https://github.com/databrickslabs/ucx#advanced-installing-ucx-on-all-workspaces-within-a-databricks-account).

## Open the README notebook

Every installation creates a README notebook that provides a detailed description of all workflows and tasks, with quick links to the workflows and dashboards. See [Readme notebook](https://github.com/databrickslabs/ucx/blob/main/README.md#readme-notebook).
