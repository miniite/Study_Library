---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/unity_catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Unity Catalog with pipelines

**Learn page, split into 9 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure Lakeflow pipelines with Unity Catalog: requirements, Unity Catalog and Hive metastore sources, permissions, lineage, and row filters and column masks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends configuring Lakeflow pipelines with Unity Catalog. Using Unity Catalog is the default for newly created pipelines.

Pipelines configured with Unity Catalog publish all defined materialized views and streaming tables to the specified catalog and schema. Unity Catalog pipelines can read from other Unity Catalog tables and volumes.

To manage permissions on the tables created by a Unity Catalog pipeline, use [GRANT and REVOKE](<../../27_Unity_Catalog/manage_privileges/_index.md>).

Note

This article discusses functionality for the current default publishing mode for pipelines. Pipelines created before February 5, 2025, might use the legacy publishing mode and `LIVE` virtual schema. See [LIVE schema (legacy)](<../live_schema.md>).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Limitations](<02_Limitations.md>)
3. [Use Hive metastore and Unity Catalog pipelines together](<03_Use_Hive_metastore_and_Unity_Catal.md>)
4. [Inactive tables](<04_Inactive_tables.md>)
5. [Write tables to Unity Catalog from a pipeline](<05_Write_tables_to_Unity_Catalog_from.md>)
6. [Ingest data into a Unity Catalog pipeline](<06_Ingest_data_into_a_Unity_Catalog_p.md>)
7. [Share materialized views](<07_Share_materialized_views.md>)
8. [Add, change, or delete data in a streaming table](<08_Add_change_or_delete_data_in_a_str.md>)
9. [Publish tables with row filters and column masks](<09_Publish_tables_with_row_filters_an.md>)
