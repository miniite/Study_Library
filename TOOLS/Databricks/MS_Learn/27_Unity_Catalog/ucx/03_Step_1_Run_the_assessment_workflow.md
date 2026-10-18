---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/ucx/03_Step_1_Run_the_assessment_workflow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use the UCX utilities to upgrade your workspace to Unity Catalog - Step 1. Run the assessment workflow

[← Install UCX](<02_Install_UCX.md>) · [Step 2. Run the group migration workflow →](<04_Step_2_Run_the_group_migration_wor.md>) · section 3/6 of [Use the UCX utilities to upgrade your workspace to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn about UCX, the Databricks Labs project that helps you upgrade your non-Unity-Catalog workspace to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The assessment workflow assesses the Unity Catalog compatibility of group identities, storage locations, storage credentials, access controls, and tables in the current workspace and provides the information necessary for planning the migration to Unity Catalog. The tasks in the assessment workflow can be executed in parallel or sequentially, depending on specified dependencies. After the assessment workflow finishes, an assessment dashboard is populated with findings and common recommendations.

The output of each workflow task is stored in Delta tables in the `$inventory_database` schema that you specify during installation. You can use these tables to perform further analysis and decision-making using an [assessment report](https://databrickslabs.github.io/ucx/docs/reference/assessment/). You can run the assessment workflow multiple times to ensure that all incompatible entities are identified and accounted for before you start the migration process.

You can trigger the assessment workflow from the UCX-generated README notebook and the Azure Databricks UI (Workflows > Jobs > [UCX] Assessment), or run the following Databricks CLI command:

```bash
databricks labs ucx ensure-assessment-run
```

For detailed instructions, see [Assessment workflow](https://databrickslabs.github.io/ucx/docs/reference/workflows/#assessment-workflow).
