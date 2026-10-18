---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/jdbc_connection/01_Benefits_of_using_a_JDBC_connectio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# JDBC connection - Benefits of using a JDBC connection + JDBC versus query federation

[← overview](<_index.md>) · [Why use JDBC versus PySpark data sources? →](<02_Why_use_JDBC_versus_PySpark_data_s.md>) · section 1/10 of [JDBC connection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Learn how to connect to external databases using JDBC with Unity Catalog connections, including driver installation, query options, and migration guidance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection](https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Benefits of using a JDBC connection

- Read and write to data sources using JDBC with the Spark Data Source API.
- Read from data sources with JDBC using the Remote Query SQL API.
- Governed access to the data source using a Unity Catalog connection.
- Create the connection one time and reuse it across any Unity Catalog compute.
- Stable for Spark and compute upgrades.
- Connection credentials are hidden from the querying user.

JDBC is complementary to [query federation](<../database_federation/_index.md>). Databricks recommends choosing query federation for the following reasons:

- Query federation provides fine-grained access controls and governance at table-level using a foreign catalog. JDBC Unity Catalog connection provides governance only at the connection level.
- Query federation pushes down Spark queries for optimal query performance.

Note

Query federation supports many popular databases, including [Oracle](<../oracle/_index.md>), [MySQL](<../mysql/_index.md>), [PostgreSQL](<../postgresql/_index.md>), [SQL Server](<../sql_server/_index.md>), and [Snowflake](<../snowflake.md>). If your database is supported, Databricks recommends using query federation instead of a JDBC connection. See [Lakehouse Federation](<../database_federation/_index.md>) for the full list of supported databases.

However, choose to use a JDBC Unity Catalog connection in the following scenarios:

- Your database is not supported by query federation.
- You want to use a specific JDBC driver.
- You need to write to the data source using Spark (query federation doesn't support writes).
- You need more flexibility, performance, and parallelization control through Spark Data Source API options.
- You want to push down source SQL queries with the Spark `query` option.
