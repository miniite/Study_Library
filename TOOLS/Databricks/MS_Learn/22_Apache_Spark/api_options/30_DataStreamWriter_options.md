---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/30_DataStreamWriter_options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataStreamWriter options

[← DataFrameWriter options - XML](<29_DataFrameWriter_options_XML.md>) · [Spark function options →](<31_Spark_function_options.md>) · section 30/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 30/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use these options with `DataStreamWriter.option()` to configure streaming writes.

#### Example

The following example sets the checkpoint location for a stream:

##### Python

```python
(df.writeStream
  .format("delta")
  .option("checkpointLocation", "/path/to/checkpoint")
  .start("/path/to/table"))
```

##### Scala

```scala
df.writeStream
  .format("delta")
  .option("checkpointLocation", "/path/to/checkpoint")
  .start("/path/to/table")
```

### Common

The following options apply to all streaming write operations.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `checkpointLocation` | None (required) | A path string | Path to the checkpoint directory for the streaming query. Required for fault tolerance and exactly-once processing guarantees. Each streaming query must use a unique checkpoint location. Databricks recommends storing checkpoints in a Unity Catalog volume or cloud storage path. See [Structured Streaming checkpoints](<../checkpoints/_index.md>). |
| `path` | None | A path string | Output path for file-based streaming sinks such as Parquet. Applies to file-based formats only. |

### Console sink

The following options apply when writing streams to the console sink.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `numRows` | `20` | Positive integers | The number of rows to display for each micro-batch when writing to the console sink. |
| `truncate` | `true` | `true`, `false` | Whether to truncate long strings when displaying rows. Set to `false` to show full string values. |

### Delta Lake

The following options apply when writing a stream to a Delta Lake table using `format("delta")`. Overwrite-only options such as `overwriteSchema`, `replaceWhere`, and `partitionOverwriteMode` are not supported for streaming writes.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `mergeSchema` | `false` | `true`, `false` | Whether to evolve the Delta Lake table schema when the streaming DataFrame contains new columns. Applies to append output mode only. Applies to [Update table schemas with schema evolution](<../../21_Tables/update_schema/_index.md>). |
| `userMetadata` | None | Any string | A user-defined string appended to the commit metadata for the write operation. Visible in the output of `DESCRIBE HISTORY`. Applies to [Enrich tables with custom metadata](<../../21_Tables/custom_metadata.md>). |

### File sink

The following option applies when writing a stream to file-based formats (Parquet, JSON, CSV, ORC, text). For format-specific options, see [DataFrameWriter options](#batch-write-options).

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `retention` | None | A time string such as `7 days` or `24 hours` | How long to retain sink metadata files used for fault tolerance and compaction. When not set, metadata files are retained indefinitely. |

### Kafka sink

The following options apply when writing to Kafka.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `kafka.bootstrap.servers` | None | A comma-separated list of `host:port` strings | Required. A comma-separated list of Kafka broker `host:port` addresses. |
| `topic` | None | Any string | The target Kafka topic for all rows. Required if the DataFrame does not include a `topic` column. |
| `kafka.*` | None | Any [Kafka producer configuration](https://kafka.apache.org/documentation/#producerconfigs) value | Any [Kafka producer configuration](https://kafka.apache.org/documentation/#producerconfigs) prefixed with `kafka.`. For example, `kafka.compression.type`. |

### Memory sink

The following options apply when writing streams to the memory sink.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `queryName` | None (required) | Any string | The name of the in-memory table that the query writes to. Required for the memory sink. Also configurable via `.queryName()`. |
| `mode` | `exactlyonce` | `exactlyonce`, `atleastonce` | Delivery guarantee for the memory sink. `exactlyonce` uses micro-batch mode with exactly-once semantics. `atleastonce` uses continuous mode with at-least-once semantics. |

### PostgreSQL sink

The following options apply when writing a stream to a Lakebase or PostgreSQL database using `format("postgresql")`. This sink is available in Databricks Runtime 18 LTS and above. For setup, authentication, and examples, see [Connect to Lakebase](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/lakebase).

#### Common

The following options apply to all connection methods:

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `batchinterval` | `100 milliseconds` | A duration string such as `50 milliseconds` | Optional. The maximum time to hold rows in the buffer before flushing. |
| `batchsize` | `1000` | Positive integers | Optional. The maximum number of rows for each database transaction. |
| `checkpointLocation` | None (required) | A path string | Required. Path to a checkpoint directory, such as a Unity Catalog volume (`/Volumes/<catalog>/<schema>/<volume>/<checkpoint-name>`). Must be unique to each query. See [Structured Streaming checkpoints](<../checkpoints/_index.md>). |
| `upsertkey` | None | A comma-separated list of column names | Optional. A comma-separated list of all columns in the target table's primary key, for example, `"id"` or `"user_id,event_type"`. See [Upsert behavior](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/lakebase#upsert). |

#### Lakebase tables not registered with Unity Catalog

The following options apply when you write to a Lakebase table not registered with Unity Catalog:

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `database` | `databricks_postgres` | Any string | Optional. The target PostgreSQL database name. |
| `dbtable` | None | A `schema.table` string | Required. The target table name in `schema.table` format. If you don't specify a schema, the default schema value is `public`. For automatic table creation, use identifiers that start with a letter or underscore and contain only letters, numbers, and underscores. |
| `endpoint` | None | A `project_id.branch_id` or `project_id.branch_id.endpoint_id` string | Required. The Lakebase endpoint, in `project_id.branch_id` or `project_id.branch_id.endpoint_id` format. The `endpoint_id` is optional. If you omit it and the branch has a single read-write endpoint, the sink selects that endpoint by default. |

#### External PostgreSQL with Unity Catalog credentials

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Workspace admins can control access to **Custom JDBC on UC Compute** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

The following options apply when you write to an external PostgreSQL database with Unity Catalog credentials. This connection method requires Databricks Runtime 19 and above.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `database` | None | Any string | Required. The target PostgreSQL database name. |
| `databricks.connection` | None | Any string | Required. The Unity Catalog connection name for Unity Catalog-managed authentication to external PostgreSQL. |
| `dbtable` | None | A `schema.table` string | Required. The existing target table name in `schema.table` format. If you don't specify a schema, the default schema value is `public`. |
