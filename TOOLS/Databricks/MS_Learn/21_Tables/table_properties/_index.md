---
id: "TOOLS/Databricks/MS_Learn/21_Tables/table_properties"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/table-properties"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Table properties reference

**Learn page, split into 2 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/table-properties)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference for Delta Lake and Apache Iceberg table properties on Azure Databricks. Covers data skipping, file size tuning, deletion vectors, compaction, change data feed, and isolation levels.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/table-properties](https://learn.microsoft.com/en-us/azure/databricks/tables/table-properties); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Delta Lake and Apache Iceberg tables use table properties to configure behavior and features, including data layout, file size, data skipping, isolation level, and change data feed.

Note

All operations that set or update table properties conflict with other concurrent write operations, causing them to fail. Databricks recommends you modify a table property only when there are no concurrent write operations on the table.

## Sections (read in order)

1. [Modify table properties + Table properties and `SparkSession` properties](<01_Modify_table_properties_Table_prop.md>)
2. [Table properties](<02_Table_properties.md>)
