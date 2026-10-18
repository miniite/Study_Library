---
id: "TOOLS/Databricks/MS_Learn/21_Tables/iceberg/01_Requirements_Create_Iceberg_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/iceberg/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Apache Iceberg in Azure Databricks? - Requirements + Create Iceberg tables in Unity Catalog

[← overview](<_index.md>) · [Access Iceberg tables using external systems →](<02_Access_Iceberg_tables_using_extern.md>) · section 1/5 of [What is Apache Iceberg in Azure Databricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Apache Iceberg on Azure Databricks supports managed and foreign Iceberg tables in Unity Catalog with ACID transactions, schema evolution, and time travel.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/iceberg/](https://learn.microsoft.com/en-us/azure/databricks/iceberg/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

To use Apache Iceberg managed or foreign tables, you must meet the following requirements:

- Use a workspace with Unity Catalog enabled.
- Use Databricks Runtime 16.4 LTS or above.

For managed tables, you must also meet the following requirement:

- A workspace with serverless compute enabled

Azure Databricks uses serverless compute to maintain Iceberg table metadata for managed tables. Serverless compute must have network connectivity to the cloud storage account that backs the table. If a firewall protects the storage account, configure serverless network connectivity so that serverless compute can reach it. The required setup depends on your cloud. For more information, see [Serverless compute plane networking](<../../26_Security_compliance/serverless_network_security.md>).

Iceberg tables that you create in Unity Catalog are [managed Iceberg tables](<../managed/_index.md>). You can create these tables using:

- Databricks Runtime or Databricks SQL
- External Iceberg-compatible engines that support the Iceberg REST Catalog API, such as Apache Spark, Flink, Trino, or Kafka. See [Access Azure Databricks tables from Apache Iceberg clients](<../../06_Data_guides/iceberg/_index.md>).

Managed Iceberg tables are fully integrated with Azure Databricks platform features:

- Unity Catalog manages lifecycle tasks like snapshot expiration and file compaction on these tables.
- [Liquid clustering](<../clustering/_index.md>) improves query performance.
- [Predictive optimization](<../predictive_optimization/_index.md>) automates operations to reduce storage costs and improve query speed.
- [materialized views](<../../07_Data_Engineering/incremental_refresh/_index.md>) support incremental refresh to keep results up to date as source data changes.
- [streaming tables](<../../09_Data_warehousing/streaming/_index.md>) support incremental data loading from Kafka and cloud object storage using Databricks SQL.

Databricks recommends using Iceberg client version 1.9.2 and above to read and write to Unity Catalog.

## Read Iceberg tables managed by other catalogs

A [foreign Iceberg table](<../foreign.md>) is an Iceberg table managed by a catalog outside Unity Catalog. The external catalog stores the table's current metadata. Azure Databricks uses [Lakehouse Federation](<../../06_Data_guides/query_federation.md>) to retrieve metadata and read the table from object storage.

Foreign Iceberg tables are read-only in Azure Databricks and have limited platform support.
