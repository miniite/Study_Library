---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/spark_data_sources/04_Compare_integration_strategies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark data sources - Compare integration strategies

[← Use a custom connector on dedicated compute](<03_Use_a_custom_connector_on_dedicate.md>) · [Migrate BigQuery JDBC workloads for Databricks Runtime 20 →](<05_Migrate_BigQuery_JDBC_workloads_fo.md>) · section 4/5 of [Spark data sources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to read from and write to external data sources using the Spark Data Source API in Azure Databricks, including bundled connectors, JDBC Unity Catalog connections, custom connectors, and PySpark data sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources](https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table compares the Spark Data Source API against Lakehouse Federation and Lakeflow Connect to help you choose the right approach for your use case.

| Feature | Spark Data Source API | Lakehouse Federation | Lakeflow Connect |
| --- | --- | --- | --- |
| Primary use case | Complex ETL, custom Spark logic, pass-through queries | Ad-hoc queries, BI reporting | High-scale, automated ingestion |
| Data movement | Loaded into Spark memory (ephemeral) | Loaded into Spark memory (ephemeral) | Copied to Delta Lake (persistent) |
| Query execution | Manual pushdown using the native `query` option | Automatic pushdown of Spark and SQL filters, joins, and aggregations | Not applicable (full table replication) |
| Governance | Unity Catalog connection (JDBC) or secret scopes | Unity Catalog (federated catalog) | Unity Catalog (managed pipeline) |
| Best for | Power users needing full Spark flexibility | Minimizing data movement while preserving governance | Production CDC and ingestion pipelines |

## Supported bundled connectors

The following data sources are bundled in Databricks Runtime and can be called directly through Spark. Reads and writes are supported on dedicated and standard compute.

Note

Writes on serverless compute are supported for PostgreSQL, SQL Server, MySQL, Snowflake, and Redshift. See [Serverless write options for bundled connectors](<../spark_data_sources_serverless_writes/_index.md>) for supported connector options.

| Data source | `spark.format()` name |
| --- | --- |
| PostgreSQL | `"postgresql"` |
| SQL Server | `"sqlserver"` |
| MySQL and MariaDB | `"mysql"` |
| Snowflake | `"snowflake"` |
| Amazon Redshift | `"redshift"` |
| Google BigQuery | `"bigquery"` |
| Azure Synapse | `"SQLDW"` |
| HTTP | `"http"` |
