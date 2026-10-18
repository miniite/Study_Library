---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/table_overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/table-overview"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are tables in Azure Databricks?

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/table-overview)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the different table types that Azure Databricks supports.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/table-overview](https://learn.microsoft.com/en-us/azure/databricks/tables/table-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Azure Databricks, a table is a structured collection of data stored within a schema. Tables are used to store, query, and manage data using SQL or Spark. The default table type is a Unity Catalog managed table, which uses Delta Lake for reliable data storage.

Azure Databricks supports three main table types, each with different ownership and data management characteristics:

| Table type | Description | Managed by | Write support |
| --- | --- | --- | --- |
| [Managed](<../21_Tables/managed/_index.md>) | Azure Databricks manages both metadata and data files. | Unity Catalog | Yes |
| [External](<../21_Tables/external.md>) | Metadata is in Azure Databricks, data is stored externally. | None or Unity Catalog | Yes |
| [Foreign](<../21_Tables/foreign.md>) | References read-only data in external systems via federation. | External system | No |
| [Temporary](<../21_Tables/temporary_tables/_index.md>) | Session-scoped tables for intermediate data storage. | None (session-scoped) | Yes |

For most use cases, Databricks recommends using managed tables.
