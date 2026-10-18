---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/query_federation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to external databases and catalogs

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the options for connecting Azure Databricks to external databases and catalogs, including Lakehouse Federation and Spark data sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/](https://learn.microsoft.com/en-us/azure/databricks/query-federation/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides multiple options for querying and accessing data in external databases and catalogs without migrating your data. Choose the approach based on your access pattern, governance requirements, write needs, and compute preferences.

## Choose an approach

The following table compares query federation and catalog federation to help you choose the right approach.

| Approach | Description | Query execution | Write support | Governance | Best for |
| --- | --- | --- | --- | --- | --- |
| Query federation | Run federated queries against external relational databases using JDBC, with automatic query pushdown and Unity Catalog governance through foreign catalogs. | Pushed down to the external database using JDBC. The query runs on both Azure Databricks and remote compute. | Not supported (read-only). | Unity Catalog foreign catalog with table-level access controls. | Ad hoc reporting, BI, and proof-of-concept access to operational databases. |
| Catalog federation | Connect external catalog platforms (such as Hive Metastore, AWS Glue, or Snowflake) so you can query their data directly in object storage. | Runs directly against object storage on Azure Databricks compute only. More cost-effective and performance-optimized than query federation. | Not supported (read-only). | Unity Catalog foreign catalog with table-level access controls. | Migrating to Unity Catalog incrementally, or maintaining a long-term hybrid model with data in an external catalog. |

## Lakehouse Federation

Lakehouse Federation is the Azure Databricks query federation platform. It provides governed, read-only access to external data through Unity Catalog foreign catalogs, with automatic query pushdown and fine-grained access controls at the table level.

There are two types of Lakehouse Federation: query federation and catalog federation.

### Query federation compared to catalog federation

The following table describes the key differences between query federation and catalog federation.

| Approach | Query path | Use case | Overview of steps |
| --- | --- | --- | --- |
| Query federation | Unity Catalog queries are pushed down to the foreign database using JDBC. The query is run both in Azure Databricks and using remote compute. | - You need ad hoc reporting or proof-of-concept access to operational data stored in external databases. - You want to minimize data movement and maintain live access to external systems.   When your source supports both Lakehouse Federation and Lakeflow Connect, Azure Databricks recommends Lakeflow Connect if performance on higher data volumes and lower latency are priorities. | - Create a connection in Unity Catalog with your access credentials and JDBC URL. - Create a foreign catalog using the connection. - Grant privileges to users on tables in the foreign catalog. - Run queries. These are pushed down to the external database. |
| Catalog federation | Unity Catalog queries directly access the foreign table in object storage. Catalog federation is available for platforms that support direct access to their catalog and storage services. The query is only run on Azure Databricks compute, meaning that catalog federation is more cost-effective and performance-optimized than query federation. | - You're migrating to Unity Catalog but need to incrementally phase in data managed from a foreign catalog. - You want a long-term hybrid model in which some data stays in an external catalog and some data is managed by Unity Catalog. | - Create a connection in Unity Catalog for accessing the external catalog. - Create a storage credential and an external location for the table paths. - Create a foreign catalog using the connection and the external location. - Grant privileges to users on tables in the foreign catalog. - Run queries. These run directly against the object storage. |

### Supported data sources

Connect to the following sources using query federation:

- [MySQL](<mysql/_index.md>)
- [PostgreSQL](<postgresql/_index.md>)
- [Teradata](<teradata/_index.md>)
- [Oracle](<oracle/_index.md>)
- [Amazon Redshift](<redshift/_index.md>)
- [Salesforce Data 360](<salesforce_data_cloud/_index.md>)
- [Snowflake](<snowflake.md#query-federation>)
- [Microsoft SQL Server](<sql_server/_index.md>)
- [Azure Synapse (SQL Data Warehouse)](<sqldw/_index.md>)
- [Google BigQuery](<bigquery/_index.md>)
- [Databricks](<databricks/_index.md>)

Connect to the following sources using catalog federation:

- [Legacy Databricks Hive metastore](<hms_federation_internal/_index.md>)
- [External Hive metastore](<hms_federation_external/_index.md>)

- [Salesforce Data 360](<salesforce_data_cloud_file_sharing.md>)
- [Snowflake](<snowflake_catalog_federation/_index.md>)
- [Palantir Foundry](<palantir_foundry/_index.md>)
- [Workday Data Connect](<workday_data_connect/_index.md>)

- [OneLake](<onelake/_index.md>)

## Spark data sources

The Spark Data Source API lets you read from and write to external databases directly from Azure Databricks. Use it when Lakehouse Federation doesn't support your source, when you need write access, or when you need more control over query execution and parallelization.

Databricks Runtime includes bundled connectors for common databases such as PostgreSQL, SQL Server, MySQL, Snowflake, and Redshift. For any JDBC-compatible database, you can use a JDBC Unity Catalog connection to bring your own driver with centralized credential management. You can also install third-party connectors on dedicated clusters or build fully custom connectors in Python using the PySpark DataSource API.

For setup instructions and full details, see [Spark data sources](<spark_data_sources/_index.md>).

## Additional resources

- [What is query federation?](<database_federation/_index.md>)
- [What is catalog federation?](<catalog_federation.md>)
- [Spark data sources](<spark_data_sources/_index.md>)
