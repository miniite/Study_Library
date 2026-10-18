---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/query/01_What_data_can_you_query_with_Azure"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query data - What data can you query with Azure Databricks?

[← overview](<_index.md>) · [Query tables by name →](<02_Query_tables_by_name.md>) · section 1/4 of [Query data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to query data from the lakehouse and external systems from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query/](https://learn.microsoft.com/en-us/azure/databricks/query/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks supports querying data in multiple formats and enterprise systems. The data you query using Azure Databricks falls into one of two broad categories: data in a Databricks lakehouse and external data.

### What data is in a Databricks lakehouse?

The Databricks Data + AI Platform stores all of your data in a Databricks lakehouse by default.

This means that when you run a basic `CREATE TABLE` statement to make a new table, you have created a lakehouse table. Lakehouse data has the following properties:

- Stored in the Delta Lake format.
- Stored in cloud object storage.
- Governed by Unity Catalog.

Most lakehouse data on Azure Databricks is registered in Unity Catalog as managed tables. Managed tables provide the easiest syntax and behave like other tables in most relational database management systems. Managed tables are recommended for most use cases and are suitable for all users who don't want to worry about the implementation details of data storage.

An *unmanaged table*, or *external table*, is a table registered with a `LOCATION` specified. The term *external* can be misleading, as external Delta tables are still lakehouse data. Unmanaged tables might be preferred by users who directly access tables from other Delta reader clients. For an overview of differences in table semantics, see [Azure Databricks tables](<../../21_Tables/tables.md>).

Some legacy workloads might exclusively interact with Delta Lake data through file paths and not register tables at all. This data is still lakehouse data, but can be more difficult to discover because it's not registered to Unity Catalog.

Note

Your workspace administrator might not have upgraded your data governance to use Unity Catalog. You can still get many of the benefits of a Databricks lakehouse without Unity Catalog, but not all functionality listed in this article or throughout the Azure Databricks documentation is supported.

### What data is considered external?

Any data that isn't in a Databricks lakehouse can be considered external data. Some examples of external data include the following:

- Foreign tables registered with Lakehouse Federation.
- Tables in the Hive metastore backed by Parquet.
- External tables in Unity Catalog backed by JSON.
- CSV data stored in cloud object storage.
- Streaming data read from Kafka.

Azure Databricks supports configuring connections to many data sources. See [Connect to data sources and external services](<../connect.md>).

While you can use Unity Catalog to govern access to and define tables against data stored in multiple formats and external systems, Delta Lake is a requirement for data to be considered in the lakehouse.

Delta Lake provides all of the transactional guarantees in Azure Databricks, which are crucial for maintaining data integrity and consistency. If you want to learn more about transactional guarantees on Azure Databricks data and why they're important, see [What are ACID guarantees on Azure Databricks?](<../../17_Architecture/acid.md>).

Most Azure Databricks users query a combination of lakehouse data and external data. Connecting with external data is always the first step for data ingestion and ETL pipelines that bring data into the lakehouse. For information about ingesting data, see [Ingest with SQL and Spark APIs](https://learn.microsoft.com/en-us/azure/databricks/ingestion/).
