---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/opensharing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query/formats/opensharing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read OpenSharing shared tables using Apache Spark DataFrames

**Learn page** · `sample` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query/formats/opensharing)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to read tables OpenSharing shared tables using Apache Spark Dataframes in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query/formats/opensharing](https://learn.microsoft.com/en-us/azure/databricks/query/formats/opensharing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides syntax examples of using Apache Spark to query data shared using [OpenSharing](<../10_Data_sharing/opensharing/_index.md>). Use the `deltasharing` keyword as a format option for DataFrame operations.

## Other options for querying shared data

You can also create queries that use shared table names in OpenSharing catalogs registered in the metastore, such as those in the following examples:

### SQL

```sql
SELECT * FROM shared_table_name
```

### Python

```python
spark.read.table("shared_table_name")
```

For more on configuring OpenSharing in Azure Databricks and querying data using shared table names, see [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<../10_Data_sharing/read_data_databricks/_index.md>).

You can use Structured Streaming to process records in shared tables incrementally. To use Structured Streaming, you must enable history sharing for the table. See [ALTER SHARE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-share). History sharing requires Databricks Runtime 12.2 LTS or above.

If the shared table has change data feed enabled on the source Delta table and history enabled on the share, you can use change data feed while reading an OpenSharing share with Structured Streaming or batch operations. See [Use change data feed on Azure Databricks](<../21_Tables/change_data_feed/_index.md>).

## Read with the OpenSharing format keyword

The `deltasharing` keyword is supported for Apache Spark DataFrame read operations, as shown in the following example:

```python
df = (spark.read
  .format("deltasharing")
  .load("<profile-path>#<share-name>.<schema-name>.<table-name>")
)
```

## Read change data feed for OpenSharing shared tables

For tables that have history shared and change data feed enabled, you can read change data feed records using Apache Spark DataFrames. History sharing requires Databricks Runtime 12.2 LTS or above.

```python
df = (spark.read
  .format("deltasharing")
  .option("readChangeFeed", "true")
  .option("startingTimestamp", "2021-04-21 05:45:46")
  .option("endingTimestamp", "2021-05-21 12:00:00")
  .load("<profile-path>#<share-name>.<schema-name>.<table-name>")
)
```

## Read OpenSharing shared tables using Structured Streaming

For tables that have history shared, you can use the shared table as a source for Structured Streaming. History sharing requires Databricks Runtime 12.2 LTS or above.

```python
streaming_df = (spark.readStream
  .format("deltasharing")
  .load("<profile-path>#<share-name>.<schema-name>.<table-name>")
)

# If CDF is enabled on the source table
streaming_cdf_df = (spark.readStream
  .format("deltasharing")
  .option("readChangeFeed", "true")
  .option("startingTimestamp", "2021-04-21 05:45:46")
  .load("<profile-path>#<share-name>.<schema-name>.<table-name>")
)
```
