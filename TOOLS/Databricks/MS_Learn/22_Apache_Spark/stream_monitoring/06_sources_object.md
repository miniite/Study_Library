---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/stream_monitoring/06_sources_object"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitoring Structured Streaming queries on Azure Databricks - sources object

[← StateOperatorProgress.customMetrics object](<05_StateOperatorProgress_customMetric.md>) · [sink object →](<07_sink_object.md>) · section 6/12 of [Monitoring Structured Streaming queries on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/12)** - Learn how to monitor Structured Streaming applications on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Object type**: `Array[SourceProgress]`

The `sources` object contains information and metrics for streaming data sources.

| Fields | Description |
| --- | --- |
| `description` | A detailed description of the streaming data source table. |
| `startOffset` | The starting offset number within the data source table at which the streaming job started. |
| `endOffset` | The last offset processed by the micro-batch. |
| `latestOffset` | The latest offset processed by the micro-batch. |
| `numInputRows` | The number of input rows processed from this source. |
| `inputRowsPerSecond` | The rate, in seconds, at which data is arriving for processing from this source. |
| `processedRowsPerSecond` | The rate at which Spark is processing data from this source. |
| `metrics` | Type: `ju.Map[String, String]`. Contains custom metrics for a specific data source. |

Azure Databricks provides the following sources object implementation:

- [Apache Kafka sources](#sources-kafka)
- [Delta Lake table sources](#sources-delta)

- [Auto Loader sources object](#sources-autoloader)
- [PubSub sources object](#sources-pubsub)
- [Pulsar sources object](#sources-pulsar)

Note

For fields defined in the form `sources.<startOffset / endOffset / latestOffset>.*` (or some variation), interpret it as one of the (up to these) 3 possible fields, all containing the indicated child field:

- `sources.startOffset.<child-field>`
- `sources.endOffset.<child-field>`
- `sources.latestOffset.<child-field>`

### Delta Lake sources object

Definitions for custom metrics used for Delta Lake table streaming data sources.

| Fields | Description |
| --- | --- |
| `sources.description` | The description of the source from which the streaming query is reading from. For example: `”DeltaSource[table]”`. |
| `sources.<startOffset / endOffset>.sourceVersion` | The version of serialization with which this offset is encoded. |
| `sources.<startOffset / endOffset>.reservoirId` | The ID of the table being read. This is used to detect misconfiguration when restarting a query. See  [Map Unity Catalog, Delta Lake, and Structured Streaming metrics table identifiers](#uc-delta-id). |
| `sources.<startOffset / endOffset>.reservoirVersion` | The version of the table that is currently processing. |
| `sources.<startOffset / endOffset>.index` | The index in the sequence of `AddFiles` in this version. This is used to break large commits into multiple batches. This index is created by sorting on `modificationTimestamp` and `path`. |
| `sources.<startOffset / endOffset>.isStartingVersion` | Identifies whether current offset marks the start of a new streaming query rather than the processing of changes that occurred after the initial data was processed. When starting a new query, all data present in the table at the start is processed first, and then any new data that arrives. |
| `sources.<startOffset / endOffset / latestOffset>.eventTimeMillis` | Event time recorded for event time ordering. The event time of initial snapshot data that's pending to be processed. Used when processing an initial snapshot with event time order. |
| `sources.latestOffset` | The latest offset processed by the micro-batch query. |
| `sources.numInputRows` | The number of input rows processed from this source. |
| `sources.inputRowsPerSecond` | The rate at which data is arriving for processing from this source. |
| `sources.processedRowsPerSecond` | The rate at which Spark is processing data from this source. |
| `sources.metrics.numBytesOutstanding` | The combined size of the outstanding files (files tracked by RocksDB). This is the backlog metric for Delta and Auto Loader as the streaming source. |
| `sources.metrics.numFilesOutstanding` | The number of outstanding files to be processed. This is the backlog metric for Delta and Auto Loader as the streaming source. |

### Apache Kafka sources object

Definitions for custom metrics used for Apache Kafka streaming data sources.

| Fields | Description |
| --- | --- |
| `sources.description` | A detailed description of the Kafka source, specifying the exact Kafka topic being read from. For example: `”KafkaV2[Subscribe[KAFKA_TOPIC_NAME_INPUT_A]]”`. |
| `sources.startOffset` | The starting offset number within the Kafka topic at which the streaming job started. |
| `sources.endOffset` | The last offset processed by the micro-batch. This could be equal to `latestOffset` for an ongoing micro-batch execution. |
| `sources.latestOffset` | The latest offset figured by the micro-batch. The micro-batching process might not process all offsets when there is throttling, which results in `endOffset` and `latestOffset` differing. |
| `sources.numInputRows` | The number of input rows processed from this source. |
| `sources.inputRowsPerSecond` | The rate at which data is arriving for processing from this source. |
| `sources.processedRowsPerSecond` | The rate at which Spark is processing data from this source. |
| `sources.metrics.avgOffsetsBehindLatest` | The average number of offsets that the streaming query is behind the latest available offset among all the subscribed topics. |
| `sources.metrics.estimatedTotalBytesBehindLatest` | The estimated number of bytes that the query process has not consumed from the subscribed topics. |
| `sources.metrics.maxOffsetsBehindLatest` | The maximum number of offsets that the streaming query is behind the latest available offset among all the subscribed topics. |
| `sources.metrics.minOffsetsBehindLatest` | The minimum number of offsets that the streaming query is behind the latest available offset among all the subscribed topics. |

In Databricks Runtime 17.1 and above, the latest Kafka offsets are fetched after each micro-batch completes. On topics that continuously receive data, backlog metrics may show small, persistent non-zero values. This is expected behavior and does not indicate that the stream is falling behind.

In Databricks Runtime 17.0 and below, the latest Kafka offsets are fetched at micro-batch start time. Backlog metrics may return `0` when streaming queries consistently consume all records available at the start of the micro-batch.

### Auto Loader source metrics

Definitions for custom metrics used for Auto Loader streaming data sources.

| Fields | Description |
| --- | --- |
| `sources.<startOffset / endOffset / latestOffset>.seqNum` | The current position in the sequence of files being processed in the order the files were discovered. |
| `sources.<startOffset / endOffset / latestOffset>.sourceVersion` | The implementation version of the cloudFiles source. |
| `sources.<startOffset / endOffset / latestOffset>.lastBackfillStartTimeMs` | The start time of the most recent backfill operation. |
| `sources.<startOffset / endOffset / latestOffset>.lastBackfillFinishTimeMs` | The end time of the most recent backfill operation. |
| `sources.<startOffset / endOffset / latestOffset>.lastInputPath` | The last user-provided input path of the stream before the stream was restarted. |
| `sources.metrics.numFilesOutstanding` | The number of files in the backlog |
| `sources.metrics.numBytesOutstanding` | The size (bytes) of the files in the backlog |
| `sources.metrics.approximateQueueSize` | The approximate size of the message queue. Only when cloudFiles.useNotifications option is enabled. |
| `sources.numInputRows` | The number of input rows processed from this source. For the `binaryFile` source format, `numInputRows` is equal to the number of files. |

### PubSub sources metrics

Definitions for custom metrics used for PubSub streaming data sources. For more details on monitoring PubSub streaming sources, see [Monitor Pub/Sub streaming metrics](https://learn.microsoft.com/en-us/azure/databricks/connect/streaming/pub-sub#monitor-pubsub-streaming-metrics).

| Fields | Description |
| --- | --- |
| `sources.<startOffset / endOffset / latestOffset>.sourceVersion` | The implementation version that this offset is encoded with. |
| `sources.<startOffset / endOffset / latestOffset>.seqNum` | The persisted sequence number that is being processed. |
| `sources.<startOffset / endOffset / latestOffset>.fetchEpoch` | The largest fetch epoch being processed. |
| `sources.metrics.numRecordsReadyToProcess` | The number of records available for processing in the current backlog. |
| `sources.metrics.sizeOfRecordsReadyToProcess` | The total size in bytes, of unprocessed data in the current backlog. |
| `sources.metrics.numDuplicatesSinceStreamStart` | The total count of duplicate records processed by the stream since it started. |

### Pulsar sources metrics

Definitions for custom metrics used for Pulsar streaming data sources.

| Fields | Description |
| --- | --- |
| `sources.metrics.numInputRows` | The number of rows processed in the current micro-batch. |
| `sources.metrics.numInputBytes` | The total number of bytes processed in the current micro-batch. |
