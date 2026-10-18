---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_tables_uc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature tables in Unity Catalog

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc)

<!-- explainer:start -->
> **From Microsoft Learn** - Create and work with feature tables in Unity Catalog. Update, browse, and govern feature tables using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Unity Catalog, any Delta table with a primary key constraint can serve as a feature table. Create feature tables using Databricks SQL, the Python client, or Lakeflow pipelines, then update, browse, and govern them using Unity Catalog.

This page applies only to workspaces that are enabled for Unity Catalog. If your workspace is not enabled for Unity Catalog, see [Work with feature tables in Workspace Feature Store (legacy)](<../feature_tables/_index.md>).

For details about the commands and parameters used in the examples on this page, see the [Feature Engineering Python API reference](https://api-docs.databricks.com/python/feature-engineering/latest/index.html).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Create a feature table in Unity Catalog](<02_Create_a_feature_table_in_Unity_Ca.md>)
3. [Use an existing Delta table in Unity Catalog as a feature table](<03_Use_an_existing_Delta_table_in_Uni.md>)
4. [Use a streaming table or materialized view created by Lakeflow pipelines as a feature table](<04_Use_a_streaming_table_or_materiali.md>)
5. [Use an existing view in Unity Catalog as a feature table](<05_Use_an_existing_view_in_Unity_Cata.md>)
6. [Update a feature table in Unity Catalog](<06_Update_a_feature_table_in_Unity_Ca.md>)
7. [Use tags with feature tables and features in Unity Catalog](<07_Use_tags_with_feature_tables_and_f.md>)
8. [Delete a feature table in Unity Catalog](<08_Delete_a_feature_table_in_Unity_Ca.md>)
