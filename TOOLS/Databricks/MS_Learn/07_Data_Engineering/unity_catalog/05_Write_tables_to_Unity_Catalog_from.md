---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/unity_catalog/05_Write_tables_to_Unity_Catalog_from"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Unity Catalog with pipelines - Write tables to Unity Catalog from a pipeline

[← Inactive tables](<04_Inactive_tables.md>) · [Ingest data into a Unity Catalog pipeline →](<06_Ingest_data_into_a_Unity_Catalog_p.md>) · section 5/9 of [Use Unity Catalog with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Configure Lakeflow pipelines with Unity Catalog: requirements, Unity Catalog and Hive metastore sources, permissions, lineage, and row filters and column masks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To write your tables to Unity Catalog, you must configure your pipeline to work with it through your workspace. When you [create a pipeline](<../configure_pipeline/_index.md>), select **Unity Catalog** under **Storage options**, select a catalog in the **Catalog** drop-down menu, and select an existing schema or enter the name for a new schema in the **Target schema** drop-down menu. To learn about Unity Catalog catalogs, see [What are catalogs in Azure Databricks?](<../../06_Data_guides/catalogs.md>). To learn about schemas in Unity Catalog,see [What are schemas in Azure Databricks?](<../../06_Data_guides/schemas.md>).

Note

When a pipeline publishes to Unity Catalog, Azure Databricks stores some backing data in the reserved `__databricks_internal` catalog. This is expected. See [The `__databricks_internal` catalog](<../../06_Data_guides/catalogs.md#databricks-internal>).
