---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_databricks/15_Access_data_in_a_shared_table_or_v"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Databricks-to-Databricks OpenSharing (for recipients) - Access data in a shared table or volume - Query a table using Apache Spark Structured Streaming

[← Access data in a shared table or volume - Query a table's history data](<14_Access_data_in_a_shared_table_or_v.md>) · [Access data in a shared table or volume - Apply row filters and column masks →](<16_Access_data_in_a_shared_table_or_v.md>) · section 15/22 of [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/22)** - Read tables, views, volumes, models, and notebooks shared with you over the Databricks-to-Databricks OpenSharing protocol, using Unity Catalog without a credential file.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If a table is shared with history, you can use it as the source for Spark Structured Streaming. Requires Databricks Runtime 12.2 LTS or above.

Supported options:

- `ignoreDeletes`: Ignore transactions that delete data.
- `ignoreChanges`: Re-process updates if files were rewritten in the source table due to a data changing operation such as `UPDATE`, `MERGE INTO`, `DELETE` (within partitions), or `OVERWRITE`. Unchanged rows can still be emitted. Therefore your downstream consumers should be able to handle duplicates. Deletes are not propagated downstream. `ignoreChanges` subsumes `ignoreDeletes`. Therefore, if you use `ignoreChanges`, your stream will not be disrupted by either deletions or updates to the source table.
- `startingVersion`: The shared table version to start from. All table changes starting from this version (inclusive) will be read by the streaming source.
- `startingTimestamp`: The timestamp to start from. All table changes committed at or after the timestamp (inclusive) will be read by the streaming source. Example: `"2023-01-01 00:00:00.0"`
- `maxFilesPerTrigger`: The number of new files to be considered in every micro-batch.
- `maxBytesPerTrigger`: The amount of data that gets processed in each micro-batch. This option sets a “soft max”, meaning that a batch processes approximately this amount of data and might process more than the limit in order to make the streaming query move forward in cases when the smallest input unit is larger than this limit.
- `readChangeFeed`: Stream read the change data feed of the shared table.

Supported triggers:

- `Trigger.ProcessingTime`: The default trigger, used when no explicit trigger is specified. Data is processed in continuous micro-batches.
- `Trigger.AvailableNow`: The query captures the shared table's server-side version at start, processes the backlog as multiple micro-batches that honor `maxFilesPerTrigger` and `maxVersionsPerRpc`, and terminates when the captured version is exhausted. Requires Databricks Runtime 18.0 or above for `responseFormat=delta`; `responseFormat=parquet` additionally requires the bundled `delta-sharing-client` jar to be 1.4.0 or above (older versions fall back to a `Trigger.AvailableNow` wrapper that does not respect `maxVersionsPerRpc`).
- `Trigger.Once`: Deprecated; use `Trigger.AvailableNow` instead. On Databricks Runtime 17.3 and below, `Trigger.AvailableNow` is automatically converted to `Trigger.Once` because native `Trigger.AvailableNow` support requires Databricks Runtime 18.0 or above.

#### Sample Structured Streaming queries

##### Scala

```scala
spark.readStream.format("deltaSharing")
.option("startingVersion", 0)
.option("ignoreChanges", true)
.option("maxFilesPerTrigger", 10)
.table("vaccine.vaccine_us.vaccine_us_distribution")
```

##### Python

```python
spark.readStream.format("deltaSharing")\
.option("startingVersion", 0)\
.option("ignoreDeletes", true)\
.option("maxBytesPerTrigger", 10000)\
.table("vaccine.vaccine_us.vaccine_us_distribution")
```

If change data feed (CDF) is enabled with the table, you can stream read the CDF.

```scala
spark.readStream.format("deltaSharing")
.option("readChangeFeed", "true")
.table("vaccine.vaccine_us.vaccine_us_distribution")
```
