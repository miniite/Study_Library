---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/spark_data_sources_serverless_writes/03_MySQL"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources-serverless-writes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serverless write options for bundled connectors - MySQL

[← SQL Server](<02_SQL_Server.md>) · [Snowflake →](<04_Snowflake.md>) · section 3/5 of [Serverless write options for bundled connectors](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Reference of supported write options for bundled Spark connectors on serverless compute in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources-serverless-writes](https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources-serverless-writes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options are supported when writing to MySQL on serverless compute.

| Option | Description |
| --- | --- |
| `host` | Hostname of the MySQL server. |
| `port` | Port number. Default: `3306`. |
| `database` | Name of the database to connect to. |
| `connectionTimeout` | Maximum time in seconds to wait for a connection. `0` disables the timeout. |
| `requireSSL` | If `true`, requires an SSL-encrypted connection to the server. Default: `false`. |
| `useSSL` | If `true`, enables SSL for the connection when supported by the server. Default: `false`. |
| `user` | Database username. |
| `password` | Database password. |
| `dbtable` | Target table name. Supports schema-qualified names (for example, `myschema.mytable`). |
| `batchsize` | Number of rows to insert per batch. Default: `1000`. |
| `numPartitions` | Number of Spark partitions for parallel write operations. |
| `queryTimeout` | Maximum time in seconds to wait for a query to complete. `0` disables the timeout. |
| `isolationLevel` | Transaction isolation level: `NONE`, `READ_COMMITTED`, `READ_UNCOMMITTED`, `REPEATABLE_READ`, or `SERIALIZABLE`. Default: `READ_UNCOMMITTED`. |
| `truncate` | If `true`, truncates the target table in `overwrite` mode instead of dropping and recreating it. Default: `false`. |
| `cascadeTruncate` | If `true`, cascades the truncation to tables with foreign key references to the target table. Default: `false`. |
