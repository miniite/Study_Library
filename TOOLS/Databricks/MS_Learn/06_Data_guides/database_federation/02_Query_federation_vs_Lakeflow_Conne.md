---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/database_federation/02_Query_federation_vs_Lakeflow_Conne"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/database-federation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is query federation? - Query federation vs. Lakeflow Connect

[← Why use Lakehouse Federation?](<01_Why_use_Lakehouse_Federation.md>) · [Connection requirements →](<03_Connection_requirements.md>) · section 2/7 of [What is query federation?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn about catalog federation in Databricks Lakehouse Federation and how to use it to query an external Hive metastore, AWS Glue, a legacy internal Databricks Hive metastore, or Snowflake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/database-federation](https://learn.microsoft.com/en-us/azure/databricks/query-federation/database-federation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Query federation allows you to query external data sources without moving your data. Databricks recommends ingestion using Lakeflow Connect managed connectors because they scale to accommodate high data volumes and lower query latency. However, you might want to query your data without moving it. When you have a choice between managed ingestion connectors and query federation, choose query federation for ad hoc reporting or proof-of-concept work on your ETL pipelines.

If your source supports it, [query-based ingestion connectors](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/query-based-overview) are a lightweight Lakeflow Connect alternative to CDC connectors. They query the source directly on a schedule using a cursor column, without requiring a gateway or staging storage. Use query-based ingestion connectors when you need recurring ingestion but don't have CDC infrastructure available.

## Overview of query federation setup

To make a dataset available for read-only querying using Lakehouse Federation, you create the following:

- A connection, a securable object in Unity Catalog that specifies a path and credentials for accessing an external database system.
- A foreign catalog, a securable object in Unity Catalog that mirrors a database in an external data system, enabling you to perform read-only queries on that data system in your Azure Databricks workspace, managing access using Unity Catalog.

## Supported data sources

Query federation supports connections to the following sources:

- [MySQL](<../mysql/_index.md>)
- [PostgreSQL](<../postgresql/_index.md>)
- [Teradata](<../teradata/_index.md>)
- [Oracle](<../oracle/_index.md>)
- [Amazon Redshift](<../redshift/_index.md>)
- [Salesforce Data 360](<../salesforce_data_cloud/_index.md>)
- [Snowflake](<../snowflake.md#query-federation>)
- [Microsoft SQL Server](<../sql_server/_index.md>)
- [Azure Synapse (SQL Data Warehouse)](<../sqldw/_index.md>)
- [Google BigQuery](<../bigquery/_index.md>)
- [Databricks](<../databricks/_index.md>)
