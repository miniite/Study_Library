---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/upgrade/05_Update_queries_and_jobs_to_work_wi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade an Azure Databricks workspace to Unity Catalog - Update queries and jobs to work with your upgraded tables and paths to data

[← Upgrade tables in your Hive metastore to Unity Catalog tables](<04_Upgrade_tables_in_your_Hive_metast.md>) · [Migrate files stored in DBFS →](<06_Migrate_files_stored_in_DBFS.md>) · section 5/9 of [Upgrade an Azure Databricks workspace to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Learn how to upgrade legacy Azure Databricks workspaces to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

While you are transitioning from the workspace-local Hive metastore to Unity Catalog, you can continue to use queries and jobs that reference the data registered in the Hive metastore, using [Hive metastore federation](<../../06_Data_guides/hms_federation_concepts/_index.md>) (recommended) or the syntax described in [Work with the legacy Hive metastore alongside Unity Catalog](<../hive_metastore/_index.md>). However, eventually you should update all queries and jobs to use Unity Catalog tables and syntax.

Likewise, update queries and jobs that use path-based access to files to use Unity Catalog [volumes](<../../06_Data_guides/volumes/_index.md>) instead.

For detailed recommendations, see [Update jobs when you upgrade legacy workspaces to Unity Catalog](<../jobs_update.md>).

## Disable access to DBFS

As part of Unity Catalog migration, Databricks recommends disabling access to DBFS in your workspaces. This ensures that all data and workflows are governed by Unity Catalog, and that you take full advantage of Unity Catalog features.

You can use the [DBFS scanner scripts](https://github.com/databrickslabs/sandbox/tree/main/dbfs-scanner) by Databricks Labs to scan your current DBFS usage and decide for each whether to register the asset in place (using an external location), migrate to Unity Catalog, or archive if you no longer need it. Databricks Labs is a public GitHub repo that isn't supported directly by Databricks.

The following sections describe how to migrate different assets from DBFS to Unity Catalog.
