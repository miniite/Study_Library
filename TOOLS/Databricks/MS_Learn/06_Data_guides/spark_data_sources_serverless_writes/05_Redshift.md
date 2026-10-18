---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/spark_data_sources_serverless_writes/05_Redshift"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources-serverless-writes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serverless write options for bundled connectors - Redshift

[← Snowflake](<04_Snowflake.md>) · [overview ↑](<_index.md>) · section 5/5 of [Serverless write options for bundled connectors](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Reference of supported write options for bundled Spark connectors on serverless compute in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources-serverless-writes](https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources-serverless-writes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections list the supported options for the Redshift connector, organized by function.

### Connection

The following options configure the connection to the Redshift cluster.

| Option | Description |
| --- | --- |
| `host` | Redshift cluster endpoint hostname. |
| `port` | Port number. Default: `5439`. |
| `database` | Redshift database name. |
| `connectionTimeout` | Maximum time in seconds to wait for a connection. |

### Authentication

The following options configure credentials for Redshift and for the S3 staging location that Redshift uses during write operations.

| Option | Description |
| --- | --- |
| `user` | Redshift username. |
| `password` | Redshift password. |
| `aws_iam_role` | ARN of the IAM role that Redshift uses to access S3 for staging data. |
| `temporary_aws_access_key_id` | Temporary AWS access key ID for S3 staging. Preferred over long-lived credentials. |
| `temporary_aws_secret_access_key` | Temporary AWS secret access key for S3 staging. |
| `temporary_aws_session_token` | Temporary AWS session token for S3 staging. |
| `forward_spark_s3_credentials` | If `true`, forwards Spark's S3 credentials to Redshift for staging. Use only when Spark and Redshift share the same S3 credentials. Default: `false`. |

### Write behavior

The following options control how data is written to the target Redshift table, including distribution, sort keys, and staging format.

| Option | Description |
| --- | --- |
| `dbtable` | Target table name. Supports schema-qualified names (for example, `myschema.mytable`). |
| `batchsize` | Number of rows per batch insert. Default: `1000`. |
| `numPartitions` | Number of Spark partitions for parallel write operations. |
| `queryTimeout` | Maximum time in seconds to wait for a query to complete. |
| `isolationLevel` | Transaction isolation level: `NONE`, `READ_COMMITTED`, `READ_UNCOMMITTED`, `REPEATABLE_READ`, or `SERIALIZABLE`. Default: `READ_UNCOMMITTED`. |
| `diststyle` | Redshift distribution style: `EVEN`, `KEY`, or `ALL`. |
| `distkey` | Column to use as the distribution key. Required when `diststyle` is `KEY`. |
| `sortkeyspec` | Sort key specification for the Redshift table (for example, `SORTKEY(col1, col2)`). |
| `csvnullstring` | String written in staging CSV files to represent `NULL` values. Default: empty string. |
| `tempformat` | Staging file format: `CSV` or `AVRO`. Default: `CSV`. |
| `truncate` | If `true`, truncates the target table in `overwrite` mode instead of dropping and recreating it. Default: `false`. |

## Write to PostgreSQL on serverless compute

This example uses `append` mode and retrieves credentials from a Databricks secret scope.

```python
df.write \
  .format("postgresql") \
  .option("host", dbutils.secrets.get(scope="<scope>", key="<host>")) \
  .option("port", "<port>") \
  .option("database", "<database-name>") \
  .option("dbtable", "<table-name>") \
  .option("user", dbutils.secrets.get(scope="<scope>", key="<user>")) \
  .option("password", dbutils.secrets.get(scope="<scope>", key="<password>")) \
  .mode("append") \
  .save()
```

## Next steps

- [Spark data sources](<../spark_data_sources/_index.md>): Setup instructions, code examples, and a comparison of Spark integration strategies.
- [JDBC connection](<../jdbc_connection/_index.md>): Use a Unity Catalog connection with a JDBC driver for options not supported by bundled connectors on serverless, or for data sources without a bundled connector.
- [Spark API options reference](<../../22_Apache_Spark/api_options/_index.md>): Reference for DataFrameReader, DataFrameWriter, and streaming options for file formats and streaming sources.
