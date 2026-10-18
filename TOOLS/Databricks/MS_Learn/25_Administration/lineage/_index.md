---
id: "TOOLS/Databricks/MS_Learn/25_Administration/lineage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lineage system tables reference

**Learn page, split into 6 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how view and analyze the table lineage and column lineage system tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page includes a reference for the two lineage system tables. These system tables build on Unity Catalog's [data lineage feature](<../../27_Unity_Catalog/data_lineage/_index.md>), allowing you to programmatically query lineage data to fuel decision making and reports. To access the tables, the schemas must be enabled in your `system` catalog. For more information, see [Enable system tables](<../system_tables/_index.md>).

Note

Both lineage tables represent a subset of all read/write events, as it is not always possible to capture lineage. Records are only emitted when lineage can be inferred. The data lineage limitations described in [Limitations](<../../27_Unity_Catalog/data_lineage/05_Limitations.md#limitations>) also apply to lineage system tables.

## Sections (read in order)

1. [Data retention + Table lineage schema](<01_Data_retention_Table_lineage_schem.md>)
2. [Column lineage schema](<02_Column_lineage_schema.md>)
3. [Entity metadata reference](<03_Entity_metadata_reference.md>)
4. [Lineage system table example](<04_Lineage_system_table_example.md>)
5. [Troubleshooting external table queries](<05_Troubleshooting_external_table_que.md>)
6. [Retrieve lineage records based on external table name](<06_Retrieve_lineage_records_based_on.md>)
