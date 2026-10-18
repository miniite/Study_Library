---
id: "TOOLS/Databricks/MS_Learn/21_Tables/iceberg"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/iceberg/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Apache Iceberg in Azure Databricks?

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/iceberg/)

<!-- explainer:start -->
> **From Microsoft Learn** - Apache Iceberg on Azure Databricks supports managed and foreign Iceberg tables in Unity Catalog with ACID transactions, schema evolution, and time travel.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/iceberg/](https://learn.microsoft.com/en-us/azure/databricks/iceberg/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Apache Iceberg](https://iceberg.apache.org/) is an open-source table format for analytics workloads that supports features like schema evolution, time travel, and hidden partitioning. Like Delta Lake, Iceberg creates an abstraction layer that allows ACID transactions on your data in object storage.

Azure Databricks supports Iceberg tables that use the Apache Parquet file format and versions 1, 2, and 3 of the Iceberg specification. Iceberg maintains atomicity and consistency by writing new metadata files for each table change. All Iceberg tables in Azure Databricks follow the open Iceberg table format specification. See the [Iceberg table specification](https://iceberg.apache.org/spec/).

An Iceberg catalog is the top-level layer of the Iceberg table architecture that returns the current metadata when loading a table. The Iceberg catalog handles operations like creating, dropping, and renaming tables.

Azure Databricks supports Iceberg tables managed by:

- [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>)
- [Foreign catalogs](<../../06_Data_guides/foreign_catalogs.md>), such as AWS Glue, Hive metastore, or Snowflake Horizon Catalog

## Sections (read in order)

1. [Requirements + Create Iceberg tables in Unity Catalog](<01_Requirements_Create_Iceberg_tables.md>)
2. [Access Iceberg tables using external systems](<02_Access_Iceberg_tables_using_extern.md>)
3. [Create a materialized view compatible with external Iceberg readers](<03_Create_a_materialized_view_compati.md>)
4. [Partition evolution](<04_Partition_evolution.md>)
5. [Limitations](<05_Limitations.md>)
