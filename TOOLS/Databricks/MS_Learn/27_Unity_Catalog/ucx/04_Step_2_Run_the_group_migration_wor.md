---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/ucx/04_Step_2_Run_the_group_migration_wor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use the UCX utilities to upgrade your workspace to Unity Catalog - Step 2. Run the group migration workflow

[← Step 1. Run the assessment workflow](<03_Step_1_Run_the_assessment_workflow.md>) · [Step 3. Run the table migration workflow →](<05_Step_3_Run_the_table_migration_wor.md>) · section 4/6 of [Use the UCX utilities to upgrade your workspace to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn about UCX, the Databricks Labs project that helps you upgrade your non-Unity-Catalog workspace to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The group migration workflow upgrades workspace-local groups to account-level groups to support Unity Catalog. It ensures that the appropriate account-level groups are available in the workspace and replicates all permissions. It also removes any unnecessary groups and permissions from the workspace. The tasks in the group migration workflow depend on the output of the assessment workflow.

The output of each workflow task is stored in Delta tables in the `$inventory_database` schema that you specify during installation. You can use these tables to perform further analysis and decision-making. You can run the group migration workflow multiple times to ensure that all groups are upgraded successfully and that all necessary permissions are assigned.

For information about running the group migration workflow, see your UCX-generated README notebook and [Group migration workflow](https://databrickslabs.github.io/ucx/docs/reference/workflows/#group-migration-workflow) in the UCX readme.
