---
id: "TOOLS/Databricks/MS_Learn/21_Tables/managed/01_Benefits_of_Unity_Catalog_managed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/managed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog managed tables for Delta Lake and Apache Iceberg - Benefits of Unity Catalog managed tables

[← overview](<_index.md>) · [Access Databricks data using external systems →](<02_Access_Databricks_data_using_exter.md>) · section 1/4 of [Unity Catalog managed tables for Delta Lake and Apache Iceberg](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Unity Catalog managed tables are the default table type in Azure Databricks, with automatic storage optimization, maintenance, and governed access for Delta Lake and Apache Iceberg clients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/managed](https://learn.microsoft.com/en-us/azure/databricks/tables/managed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog managed tables optimize storage costs and query speeds, and allow interoperability with third-party tools for Delta Lake and Apache Iceberg. To simplify data management and performance, these managed tables use AI-powered technologies, such as file size compaction and intelligent statistics collection.

Managed tables support interoperability by allowing access from Delta Lake and Apache Iceberg clients. See [Access Databricks data using external systems](#ext-access).

The following features are unique to Unity Catalog managed tables, and aren't available for external tables and foreign tables:

| Feature | Benefits | Configuration |
| --- | --- | --- |
| [Catalog commits](<../catalog_commits.md>) | Enables [multi-statement transactions](<../transactions/_index.md>) across tables, faster query planning, enforceable schema and constraint changes, and safe writes from external engines. | Turned off by default. To turn on, set the `delta.feature.catalogManaged` table property. See [Enable catalog commits](<../catalog_commits.md#enable-cmc>). |
| [Predictive optimization](<../predictive_optimization/_index.md>) | Automatically optimizes data layout and compute using AI, without manual maintenance operations. Databricks recommends enabling predictive optimization for all managed tables to reduce storage and compute costs. | Enabled by default for accounts created on or after November 11, 2024. Azure Databricks is gradually enabling it for existing accounts. To configure, see [Enable predictive optimization](<../predictive_optimization/_index.md>). |
| [Multi-statement transactions](<../transactions/_index.md>) | Run multiple SQL statements across one or more tables as a single atomic commit with ACID guarantees. All changes succeed together or roll back together. Use for [stored procedures](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-procedure) and [SQL scripting](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-scripting). | Turned off by default. To choose a transaction mode, see [Transaction modes](<../transaction_modes/_index.md>). |
| [Automatic liquid clustering](<../clustering/_index.md>) | For tables with [predictive optimization](<../predictive_optimization/_index.md>), automatically selects and updates clustering keys as query patterns change to improve performance and lower costs. | Turned off by default. To configure, see [Enable liquid clustering](<../clustering/_index.md>). |
| Metadata caching | In-memory caching of transaction metadata improves query performance by minimizing requests to the transaction log stored in the cloud. | Enabled by default. Not configurable. |
| [Full-text search indexes](<../full_text_search_indexes/_index.md>) | Accelerates substring and keyword lookups on text columns using the `search` and `isearch` functions. Azure Databricks skips files that can't contain matching rows, reducing the amount of data scanned. | Turned off by default. Create with `CREATE SEARCH INDEX`. *In [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Requires Databricks Runtime 18.2 and above.* |
| [Automatic file deletion after a `DROP TABLE` command](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-drop-table) | When you drop a managed table, Azure Databricks deletes the data files in cloud storage after the recovery period expires (default 7 days), reducing storage costs. For external tables, you must manually delete the files from your storage bucket. | Enabled by default. You can configure the recovery period at the catalog or schema level. See [Drop a managed table](#drop-managed-table). |
