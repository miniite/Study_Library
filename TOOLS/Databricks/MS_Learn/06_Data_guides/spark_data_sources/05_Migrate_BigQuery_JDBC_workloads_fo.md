---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/spark_data_sources/05_Migrate_BigQuery_JDBC_workloads_fo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark data sources - Migrate BigQuery JDBC workloads for Databricks Runtime 20

[← Compare integration strategies](<04_Compare_integration_strategies.md>) · [overview ↑](<_index.md>) · section 5/5 of [Spark data sources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to read from and write to external data sources using the Spark Data Source API in Azure Databricks, including bundled connectors, JDBC Unity Catalog connections, custom connectors, and PySpark data sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources](https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Starting with Databricks Runtime 20, Databricks Runtime no longer includes the bundled BigQuery JDBC driver. Databricks Runtime 19 and earlier continue to include the driver. This change affects classic compute workloads that use Spark JDBC with a `jdbc:bigquery:` URL.

To find affected workloads, search their code and configuration for a `jdbc:bigquery:` URL. This JDBC path is separate from the bundled Google BigQuery connector, which uses `.format("bigquery")` and remains available. Without an installed BigQuery JDBC driver, affected workloads fail with a driver-not-found error.

Before moving an affected workload to Databricks Runtime 20 or later, choose one of the following options:

- For read-only workloads, use [Lakehouse Federation](<../bigquery/_index.md>) to query BigQuery through a foreign catalog.
- Replace Spark JDBC reads and writes with the bundled Google BigQuery connector. See [Use a bundled connector](#bundled-connector) and [Supported bundled connectors](#supported-connectors).
- [Use a JDBC Unity Catalog connection](#jdbc-uc-connection) with your own BigQuery JDBC driver.
- On dedicated classic compute, [install your own BigQuery JDBC driver](#custom-connector).
- Keep the workload on Databricks Runtime 19 or earlier until you complete one of these changes.

For information about the drivers available from Google, see [BigQuery ODBC and JDBC drivers](https://cloud.google.com/bigquery/docs/reference/odbc-jdbc-drivers).

## Limitations

The following limitations apply when using the Spark Data Source API in Azure Databricks.

- Spark options for bundled data sources are limited to `query`, `dbtable`, and a small set of connector-specific options.
- Custom third-party Spark JARs can only be installed on dedicated compute. For serverless or standard compute, use bundled connectors or JDBC Unity Catalog connections.
- PySpark custom data sources require Databricks Runtime 15.4 LTS or above.
