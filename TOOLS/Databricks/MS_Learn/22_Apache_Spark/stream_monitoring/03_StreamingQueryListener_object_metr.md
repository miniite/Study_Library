---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/stream_monitoring/03_StreamingQueryListener_object_metr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitoring Structured Streaming queries on Azure Databricks - StreamingQueryListener object metrics

[← Defining observable metrics in Structured Streaming](<02_Defining_observable_metrics_in_Str.md>) · [stateOperators object →](<04_stateOperators_object.md>) · section 3/12 of [Monitoring Structured Streaming queries on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/12)** - Learn how to monitor Structured Streaming applications on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Fields | Description |
| --- | --- |
| `id` | A unique query ID that persists across restarts. |
| `runId` | A query ID that is unique for every start/restart. See [StreamingQuery.runId()](https://spark.apache.org/docs/latest/api/python/reference/pyspark.ss/api/pyspark.sql.streaming.StreamingQuery.runId.html). |
| `name` | The user-specified name of the query. Name is null if no name is specified. |
| `timestamp` | The timestamp for the execution of the micro-batch. |
| `batchId` | A unique ID for the current batch of data being processed. In the case of retries after a failure, a given batch ID may be executed more than once. Similarly, when there is no data to be processed, the batch ID is not incremented. |
| `batchDuration` | The processing duration of a batch operation, in milliseconds. |
| `numInputRows` | The aggregate (across all sources) number of records processed in a trigger. |
| `inputRowsPerSecond` | The aggregate (across all sources) rate of arriving data. |
| `processedRowsPerSecond` | The aggregate (across all sources) rate at which Spark is processing data. |

`StreamingQueryListener` also defines the following fields which contain objects you can examine for customer metrics and source progress details:

| Fields | Description |
| --- | --- |
| `durationMs` | Type: `ju.Map[String, JLong]`. See [durationMs object](#durationms). |
| `eventTime` | Type: `ju.Map[String, String]`. See [eventTime object](#eventtime). |
| `stateOperators` | Type: `Array[StateOperatorProgress]`. See [stateOperators object](#stateoperators). |
| `sources` | Type: `Array[SourceProgress]`. See [sources object](#sourceprogress). |
| `sink` | Type: `SinkProgress`. See [sink object](#sinkprogress). |
| `observedMetrics` | Type: `ju.Map[String, Row]`. Named arbitrary aggregate functions that can be defined on a DataFrame/query (such as `df.observe`). |

### durationMs object

**Object type**: `ju.Map[String, JLong]`

Information about the time it takes to complete various stages of the micro-batch execution process.

| Fields | Description |
| --- | --- |
| `durationMs.addBatch` | The time taken to execute the micro-batch. This excludes the time Spark takes to plan the micro-batch. |
| `durationMs.getBatch` | The time it takes to retrieve the metadata about the offsets from the source. |
| `durationMs.latestOffset` | The latest offset consumed for the micro-batch. This progress object refers to the time taken to retrieve the latest offset from sources. |
| `durationMs.queryPlanning` | The time taken to generate the execution plan. |
| `durationMs.triggerExecution` | The time it takes to plan and execute the micro-batch. |
| `durationMs.walCommit` | The time taken to commit the new available offsets. |
| `durationMs.commitBatch` | The time taken to commit the data written to the sink during `addBatch`. Only present for sinks that support commit. |
| `durationMs.commitOffsets` | The time taken to commit the batch to the commit log. |

### eventTime object

**Object type**: `ju.Map[String, String]`

Information about the event time value seen within the data being processed in the micro-batch. This data is used by the watermark to figure out how to trim the state for processing stateful aggregations defined in the Structured Streaming job.

| Fields | Description |
| --- | --- |
| `eventTime.avg` | The average event time seen in that trigger. |
| `eventTime.max` | The maximum event time seen in that trigger. |
| `eventTime.min` | The minimum event time seen in that trigger. |
| `eventTime.watermark` | The value of the watermark used in that trigger. |
