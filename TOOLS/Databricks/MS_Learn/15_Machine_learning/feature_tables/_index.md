---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/feature-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with feature tables in Workspace Feature Store (legacy)

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/feature-tables)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create and work with feature tables in the Workspace Feature Store in Databricks including how to update, control access, and browse feature tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/feature-tables](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/feature-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This documentation covers the Workspace Feature Store. Databricks recommends using [Feature Engineering in Unity Catalog](<../feature_tables_uc/_index.md>). Workspace Feature Store will be deprecated in the future.

For information about working with feature tables in Unity Catalog, see [Feature tables in Unity Catalog](<../feature_tables_uc/_index.md>).

This page describes how to create and work with feature tables in the Workspace Feature Store.

Note

If your workspace is enabled for Unity Catalog, any table managed by Unity Catalog that has a primary key is automatically a feature table that you can use for model training and inference. All Unity Catalog capabilities, such as security, lineage, tagging, and cross-workspace access, are automatically available to the feature table. For information about working with feature tables in a Unity Catalog-enabled workspace, see [Feature tables in Unity Catalog](<../feature_tables_uc/_index.md>).

For information about tracking feature lineage and freshness, see [Explore features and lineage (legacy)](<../ui.md>).

Note

Database and feature table names can contain only alphanumeric characters and underscores (\_).

## Sections (read in order)

1. [Create a database for feature tables](<01_Create_a_database_for_feature_tabl.md>)
2. [Create a feature table in Databricks Feature Store](<02_Create_a_feature_table_in_Databric.md>)
3. [Update a feature table](<03_Update_a_feature_table.md>)
4. [Work with feature table tags](<04_Work_with_feature_table_tags.md>)
5. [Update data sources for a feature table](<05_Update_data_sources_for_a_feature.md>)
6. [Delete a feature table](<06_Delete_a_feature_table.md>)
