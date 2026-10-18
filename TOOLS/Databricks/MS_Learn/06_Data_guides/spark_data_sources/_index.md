---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/spark_data_sources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark data sources

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to read from and write to external data sources using the Spark Data Source API in Azure Databricks, including bundled connectors, JDBC Unity Catalog connections, custom connectors, and PySpark data sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources](https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Spark Data Source API lets you read from and write to external databases directly from Azure Databricks. Use it only when you need the full flexibility of the Spark engine, want to execute native queries on the source, or require write access to external systems. In general, Azure Databricks recommends governed, read-only access with automatic Spark or SQL query pushdown. See [What is query federation?](<../database_federation/_index.md>).

The Spark Data Source API has specific behaviors for connectivity, query execution, and schema detection.

- The primary workload and any subsequent Spark transformations run on the Azure Databricks Spark cluster.
- When using the `query` option, the specified SQL statement runs entirely on the external data source. Spark fetches the results without performing transformation pushdown on the query string.
- The connection requires either a Azure Databricks-bundled connector, a user-provided JDBC driver, or a PySpark custom data source.
- Spark automatically reads the schema from the external database table and maps its types to Spark SQL types.

## Sections (read in order)

1. [Use a bundled connector](<01_Use_a_bundled_connector.md>)
2. [Use a JDBC Unity Catalog connection](<02_Use_a_JDBC_Unity_Catalog_connectio.md>)
3. [Use a custom connector on dedicated compute](<03_Use_a_custom_connector_on_dedicate.md>)
4. [Compare integration strategies](<04_Compare_integration_strategies.md>)
5. [Migrate BigQuery JDBC workloads for Databricks Runtime 20](<05_Migrate_BigQuery_JDBC_workloads_fo.md>)
