---
id: "TOOLS/Databricks/MS_Learn/21_Tables/managed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/managed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog managed tables for Delta Lake and Apache Iceberg

**Learn page, split into 4 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/managed)

<!-- explainer:start -->
> **From Microsoft Learn** - Unity Catalog managed tables are the default table type in Azure Databricks, with automatic storage optimization, maintenance, and governed access for Delta Lake and Apache Iceberg clients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/managed](https://learn.microsoft.com/en-us/azure/databricks/tables/managed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog managed tables are the default and recommended table type in Azure Databricks for Delta Lake and Apache Iceberg. Unity Catalog manages all read, write, storage, and optimization responsibilities. See [Convert external or foreign Delta Lake tables to Unity Catalog managed tables](<../convert_to_managed/_index.md>).

Data files for managed tables are stored in the schema or catalog containing them. See [Specify a managed storage location in Unity Catalog](<../../06_Data_guides/managed_storage.md>).

Compared to [external](<../external.md>) and [foreign](<../foreign.md>) tables, managed tables cost less to store and query, maintain and optimize themselves automatically, and stay accessible to external clients through open APIs.

You can work with managed tables across all languages and products supported in Azure Databricks. You need certain privileges to create, update, delete, or query managed tables. See [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).

Note

This page only describes Unity Catalog managed tables. For managed tables in the legacy Hive metastore, see [Database objects in the legacy Hive metastore](<../../06_Data_guides/hive_metastore/_index.md>).

## Sections (read in order)

1. [Benefits of Unity Catalog managed tables](<01_Benefits_of_Unity_Catalog_managed.md>)
2. [Access Databricks data using external systems](<02_Access_Databricks_data_using_exter.md>)
3. [Create a managed table](<03_Create_a_managed_table.md>)
4. [Drop a managed table](<04_Drop_a_managed_table.md>)
