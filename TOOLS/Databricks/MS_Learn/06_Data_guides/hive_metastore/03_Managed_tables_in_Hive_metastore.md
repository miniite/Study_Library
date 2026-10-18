---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hive_metastore/03_Managed_tables_in_Hive_metastore"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Database objects in the legacy Hive metastore - Managed tables in Hive metastore

[← Schemas in Hive metastore](<02_Schemas_in_Hive_metastore.md>) · [Views in Hive metastore →](<04_Views_in_Hive_metastore.md>) · section 3/5 of [Database objects in the legacy Hive metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about differences between Unity Catalog database objects and database objects in the legacy Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore](https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Managed tables in Hive metastore do not have any of the performance benefits of managed tables in Unity Catalog. Like Unity Catalog managed tables, Hive metastore managed tables use Delta Lake by default. However, in Hive metastore, unlike Unity Catalog, you can also create a managed table using most of the other data formats supported by Azure Databricks.

Managed tables in Hive metastore are always created in the storage location of the containing schema. The compute that you use to query a managed table must have access to the storage location.

Hive metastore does not manage the data layout of managed tables the way that Unity Catalog does. When you drop a managed table in Hive metastore, all underlying data files are deleted immediately. In Unity Catalog, on the other hand, you can `UNDROP` a managed table for 7 days, and data is permanently deleted within 30 days.

You can use path-based access to read or write data in Hive metastore managed tables, while in Unity Catalog you cannot and do not need to.

## External tables in Hive metastore

Most tables created in Azure Databricks before the introduction of Unity Catalog were configured as external tables in the Hive metastore. Legacy recommendations that favored external tables usually focused on a few key aspects:

- You could register an external table on top of existing data in cloud object storage.
- You could directly access data files in external tables from external systems for reads or writes.
- Data files were not deleted if the table was dropped accidentally.
- Because external tables require a `LOCATION`, production data was less likely to accidentally end up in the DBFS root.

Azure Databricks now recommends Unity Catalog managed tables for most tabular data storage. See [Unity Catalog managed tables for Delta Lake and Apache Iceberg](<../../21_Tables/managed/_index.md>).
