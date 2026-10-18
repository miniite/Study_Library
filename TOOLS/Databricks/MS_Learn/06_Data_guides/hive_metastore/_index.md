---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hive_metastore"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Database objects in the legacy Hive metastore

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about differences between Unity Catalog database objects and database objects in the legacy Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore](https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure Databricks documentation focuses on working with data objects using Unity Catalog, but most of the instructions also apply to working with objects registered in the legacy Hive metastore.

This article focuses on how to work with database objects registered in the legacy Hive metastore. Specifically, this article calls out where working with Hive metastore objects differs from working with Unity Catalog objects. It also describes other behaviors that might be unexpected.

Databricks recommends that you migrate all data from the legacy Hive metastore to Unity Catalog. See [Upgrade Hive tables and views to Unity Catalog](<../../27_Unity_Catalog/migrate/_index.md>).

## Sections (read in order)

1. [How does Hive metastore data governance work?](<01_How_does_Hive_metastore_data_gover.md>)
2. [Schemas in Hive metastore](<02_Schemas_in_Hive_metastore.md>)
3. [Managed tables in Hive metastore](<03_Managed_tables_in_Hive_metastore.md>)
4. [Views in Hive metastore](<04_Views_in_Hive_metastore.md>)
5. [Legacy Hive tables and HiveQL support](<05_Legacy_Hive_tables_and_HiveQL_supp.md>)
