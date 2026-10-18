---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_open/02_Apache_Spark_Read_shared_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared with bearer tokens - Apache Spark: Read shared data

[← Prerequisites + Iceberg clients: Read shared data](<01_Prerequisites_Iceberg_clients_Read.md>) · [Pandas: Read shared data →](<03_Pandas_Read_shared_data.md>) · section 2/5 of [Read data shared with bearer tokens](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to read data that has been shared with you using the OpenSharing open sharing protocol, which uses a credential file (token-based security) for access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow these steps to access shared data using Spark 3.x or above.

These instructions assume that you have access to the credential file that was shared by the data provider. See [Get access in the Databricks-to-Open sharing model](<../recipient/_index.md>).

Important

Ensure your credential file is accessible by Apache Spark by using an absolute path. The path can refer to a cloud object or Unity Catalog volume.

Note

If you are using Spark on a Azure Databricks workspace that is enabled for Unity Catalog, and you used the import provider UI to import the provider and share, the instructions in this section do not apply to you. You can access shared tables just as you would any other table that is registered in Unity Catalog. You do not need to install the `delta-sharing` Python connector or provide the path to the credential file. See [Import a provider and read shared data in Azure Databricks](<../read_data_open_databricks/_index.md>).

### Install the OpenSharing Python and Spark connectors

To access metadata related to the shared data, such as the list of tables shared with you, do the following. This example uses Python.

1. Install the [delta-sharing Python connector](https://delta.io/connectors/). For information about Python connector limitations, see  [OpenSharing Python connector limitations](#python-limitations).

   ```bash
   pip install delta-sharing
   ```
2. Install the [Apache Spark connector](https://go.delta.io/sharing).

### List shared tables using Spark

List the tables in the share. In the following example, replace `<profile-path>` with the location of the credential file.

```python
import delta_sharing

client = delta_sharing.SharingClient(f"<profile-path>/config.share")

client.list_all_tables()
```

The result is an array of tables, along with metadata for each table. The following output shows two tables:

```console
Out[10]: [Table(name='example_table', share='example_share_0', schema='default'), Table(name='other_example_table', share='example_share_0', schema='default')]
```

If the output is empty or doesn't contain the tables you expect, contact the data provider.

### Access shared data using Spark

Run the following, replacing these variables:

- `<profile-path>`: the location of the credential file.
- `<share-name>`: the value of `share=` for the table.
- `<schema-name>`: the value of `schema=` for the table.
- `<table-name>`: the value of `name=` for the table.
- `<version-as-of>`: optional. The version of the table to load the data. Only works if the data provider shares the history of the table. Requires `delta-sharing-spark` 0.5.0 or above.
- `<timestamp-as-of>`: optional. Load the data at the version before or at the given timestamp. Only works if the data provider shares the history of the table. Requires `delta-sharing-spark` 0.6.0 or above.

#### Python

```python
delta_sharing.load_as_spark(f"<profile-path>#<share-name>.<schema-name>.<table-name>", version=<version-as-of>)

spark.read.format("deltaSharing")\
.option("versionAsOf", <version-as-of>)\
.load("<profile-path>#<share-name>.<schema-name>.<table-name>")\
.limit(10)

delta_sharing.load_as_spark(f"<profile-path>#<share-name>.<schema-name>.<table-name>", timestamp=<timestamp-as-of>)

spark.read.format("deltaSharing")\
.option("timestampAsOf", <timestamp-as-of>)\
.load("<profile-path>#<share-name>.<schema-name>.<table-name>")\
.limit(10)
```

#### Scala

```scala
spark.read.format("deltaSharing")
.option("versionAsOf", <version-as-of>)
.load("<profile-path>#<share-name>.<schema-name>.<table-name>")
.limit(10)

spark.read.format("deltaSharing")
.option("timestampAsOf", <version-as-of>)
.load("<profile-path>#<share-name>.<schema-name>.<table-name>")
.limit(10)
```

### Access shared change data feed using Spark

If the table history has been shared with you and change data feed (CDF) is enabled on the source table, access the change data feed by running the following, replacing these variables. Requires `delta-sharing-spark` 0.5.0 or above.

One start parameter must be provided.

- `<profile-path>`: the location of the credential file.
- `<share-name>`: the value of `share=` for the table.
- `<schema-name>`: the value of `schema=` for the table.
- `<table-name>`: the value of `name=` for the table.
- `<starting-version>`: optional. The starting version of the query, inclusive. Specify as a Long.
- `<ending-version>`: optional. The ending version of the query, inclusive. If the ending version is not provided, the API uses the latest table version.
- `<starting-timestamp>`: optional. The starting timestamp of the query, this is converted to a version created greater or equal to this timestamp. Specify as a string in the format `yyyy-mm-dd hh:mm:ss[.fffffffff]`.
- `<ending-timestamp>`: optional. The ending timestamp of the query, this is converted to a version created earlier or equal to this timestamp. Specify as a string in the format `yyyy-mm-dd hh:mm:ss[.fffffffff]`

#### Python

```python
delta_sharing.load_table_changes_as_spark(f"<profile-path>#<share-name>.<schema-name>.<table-name>",
  starting_version=<starting-version>,
  ending_version=<ending-version>)

delta_sharing.load_table_changes_as_spark(f"<profile-path>#<share-name>.<schema-name>.<table-name>",
  starting_timestamp=<starting-timestamp>,
  ending_timestamp=<ending-timestamp>)

spark.read.format("deltaSharing").option("readChangeFeed", "true")\
.option("startingVersion", <starting-version>)\
.option("endingVersion", <ending-version>)\
.load("<profile-path>#<share-name>.<schema-name>.<table-name>")

spark.read.format("deltaSharing").option("readChangeFeed", "true")\
.option("startingTimestamp", <starting-timestamp>)\
.option("endingTimestamp", <ending-timestamp>)\
.load("<profile-path>#<share-name>.<schema-name>.<table-name>")
```

#### Scala

```scala
spark.read.format("deltaSharing").option("readChangeFeed", "true")
.option("startingVersion", <starting-version>)
.option("endingVersion", <ending-version>)
.load("<profile-path>#<share-name>.<schema-name>.<table-name>")

spark.read.format("deltaSharing").option("readChangeFeed", "true")
.option("startingTimestamp", <starting-timestamp>)
.option("endingTimestamp", <ending-timestamp>)
.load("<profile-path>#<share-name>.<schema-name>.<table-name>")
```

If the output is empty or doesn't contain the data you expect, contact the data provider.

### Access a shared table using Spark Structured Streaming

If the table history is shared with you, you can stream read the shared data. Requires `delta-sharing-spark` 0.6.0 or above.

Supported options:

- `ignoreDeletes`: Ignore transactions that delete data.
- `ignoreChanges`: Re-process updates if files were rewritten in the source table due to a data changing operation such as `UPDATE`, `MERGE INTO`, `DELETE` (within partitions), or `OVERWRITE`. Unchanged rows can still be emitted. Therefore, your downstream consumers should be able to handle duplicates. Deletes are not propagated downstream. `ignoreChanges` subsumes `ignoreDeletes`. Therefore, if you use `ignoreChanges`, your stream is not disrupted by either deletions or updates to the source table.
- `startingVersion`: The shared table version to start from. All table changes starting from this version (inclusive) are read by the streaming source.
- `startingTimestamp`: The timestamp to start from. All table changes committed at or after the timestamp (inclusive) are read by the streaming source. Example: `"2023-01-01 00:00:00.0"`.
- `maxFilesPerTrigger`: The number of new files to be considered in every micro-batch.
- `maxBytesPerTrigger`: The amount of data that gets processed in each micro-batch. This option sets a “soft max”, meaning that a batch processes approximately this amount of data and may process more than the limit in order to make the streaming query move forward in cases when the smallest input unit is larger than this limit.
- `readChangeFeed`: Stream read the change data feed of the shared table.

Supported triggers:

- `Trigger.ProcessingTime`: The default trigger, used when no explicit trigger is specified. Data is processed in continuous micro-batches.
- `Trigger.AvailableNow`: The query captures the shared table's server-side version at start, processes the backlog as multiple micro-batches that honor `maxFilesPerTrigger` and `maxVersionsPerRpc`, and terminates when the captured version is exhausted. Requires `delta-sharing-spark` 1.4.0 or above. Older versions fall back to a `Trigger.AvailableNow` wrapper that does not respect `maxVersionsPerRpc`.
- `Trigger.Once`: Deprecated; use `Trigger.AvailableNow` instead. With `delta-sharing-spark` versions below 1.4.0, `Trigger.AvailableNow` falls back to a wrapper that does not respect `maxVersionsPerRpc`.

#### Sample Structured Streaming queries

##### Python

```python
spark.readStream.format("deltaSharing")\
.option("startingVersion", 0)\
.option("ignoreDeletes", true)\
.option("maxBytesPerTrigger", 10000)\
.load("<profile-path>#<share-name>.<schema-name>.<table-name>")
```

##### Scala

```scala
spark.readStream.format("deltaSharing")
.option("startingVersion", 0)
.option("ignoreChanges", true)
.option("maxFilesPerTrigger", 10)
.load("<profile-path>#<share-name>.<schema-name>.<table-name>")
```

See also [Structured Streaming concepts](<../../22_Apache_Spark/concepts.md>).

### Read tables with deletion vectors or column mapping enabled

Deletion vectors are a storage optimization feature that your provider can enable on shared Delta tables. See [Deletion vectors in Databricks](<../../21_Tables/deletion_vectors.md>).

Azure Databricks also supports column mapping for Delta tables. See [Rename and drop columns with Delta Lake column mapping](<../../21_Tables/column_mapping.md>).

If your provider shared a table with deletion vectors or column mapping enabled, you can read the table using compute that is running `delta-sharing-spark` 3.1 or above. If you are using Databricks clusters, you can perform batch reads using a cluster running Databricks Runtime 14.1 or above. CDF and streaming queries require Databricks Runtime 14.2 or above.

You can perform batch queries as-is, because they can automatically resolve `responseFormat` based on the table features of the shared table.

To read a change data feed (CDF) or to perform streaming queries on shared tables with deletion vectors or column mapping enabled, you must set the additional option `responseFormat=delta`.

The following examples show batch, CDF, and streaming queries:

```scala
import org.apache.spark.sql.SparkSession

val spark = SparkSession
        .builder()
        .appName("...")
        .master("...")
        .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
        .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
        .getOrCreate()

val tablePath = "<profile-file-path>#<share-name>.<schema-name>.<table-name>"

// Batch query
spark.read.format("deltaSharing").load(tablePath)

// CDF query
spark.read.format("deltaSharing")
  .option("readChangeFeed", "true")
  .option("responseFormat", "delta")
  .option("startingVersion", 1)
  .load(tablePath)

// Streaming query
spark.readStream.format("deltaSharing").option("responseFormat", "delta").load(tablePath)
```

### Read row tracking columns in shared tables

If the data provider has enabled row tracking on a shared table, you can query the row tracking metadata columns using Scala Spark. See [Row tracking in Azure Databricks](<../../21_Tables/row_tracking.md>) for a list of available columns.

You must set the `responseFormat` option to `delta`.

```scala
spark.read.format("deltaSharing")
  .option("responseFormat", "delta")
  .load("<profile-path>#<share-name>.<schema-name>.<table-name>")
  .select("_metadata.row_id")
  .show()
```

Note

Only the delta response format is supported for querying row tracking columns in the Spark client. Dump connectors are not supported.
