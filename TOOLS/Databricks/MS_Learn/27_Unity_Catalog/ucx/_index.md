---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/ucx"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use the UCX utilities to upgrade your workspace to Unity Catalog

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about UCX, the Databricks Labs project that helps you upgrade your non-Unity-Catalog workspace to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article introduces [UCX](https://github.com/databrickslabs/ucx), a Databricks Labs project that provides tools to help you upgrade your non-Unity-Catalog workspace to Unity Catalog.

Note

UCX, like all projects in the databrickslabs GitHub account, is provided for your exploration only, and is not formally supported by Databricks with service-level agreements (SLAs). It is provided as-is. We make no guarantees of any kind. Do not submit a Databricks support ticket relating to issues that arise from the use of this project. Instead, file a [GitHub issue](https://github.com/databrickslabs/ucx/issues/new/choose). Issues will be reviewed as time permits, but there are no formal SLAs for support.

The UCX project provides the following migration tools and workflows:

1. [Assessment workflow](#assessment) to help you plan your migration.
2. [Group migration workflow](#group) to help you upgrade group membership from your workspace to your Databricks account and migrate permissions to the new account-level groups.
3. [Table migration workflow](#table) to help you upgrade tables that are registered in your workspace's Hive metastore to the Unity Catalog metastore. This workflow also helps you migrate storage locations and the credentials required to access them.

This diagram shows the overall migration flow, identifying migration workflows and utilities by name:

![UCX migration workflows chart](<../../_media/ucx_migration_flow_761bd6_b51cb0.png>)

Note

The code migration workflow that is depicted in the diagram remains under development and is not yet available.

For a demo of upgrading your workspace using UCX, see [Schema Upgrade Using UCX](https://app.getreprise.com/launch/96m2d3n/).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Install UCX](<02_Install_UCX.md>)
3. [Step 1. Run the assessment workflow](<03_Step_1_Run_the_assessment_workflow.md>)
4. [Step 2. Run the group migration workflow](<04_Step_2_Run_the_group_migration_wor.md>)
5. [Step 3. Run the table migration workflow](<05_Step_3_Run_the_table_migration_wor.md>)
6. [Additional tools](<06_Additional_tools.md>)
