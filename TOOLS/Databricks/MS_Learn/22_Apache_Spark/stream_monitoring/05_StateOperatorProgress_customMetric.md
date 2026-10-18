---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/stream_monitoring/05_StateOperatorProgress_customMetric"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitoring Structured Streaming queries on Azure Databricks - StateOperatorProgress.customMetrics object

[← stateOperators object](<04_stateOperators_object.md>) · [sources object →](<06_sources_object.md>) · section 5/12 of [Monitoring Structured Streaming queries on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/12)** - Learn how to monitor Structured Streaming applications on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Object type**: `ju.Map[String, JLong]`

`StateOperatorProgress` has a field, `customMetrics`, which contains the metrics specific to feature you are using when gathering those metrics.

| Feature | Description |
| --- | --- |
| RocksDB state store | [Metrics for RocksDB state store](#rocksdb-custommetrics). |
| HDFS state store | [Metrics for HDFS state store](#hdfsstatestore-custommetrics). |
| Stream deduplication | [Metrics for row deduplication](#deduplicateoperators-custommetrics). |
| Stream aggregation | [Metrics for row aggregation](#aggregationoperators-custommetrics). |
| Stream join operator | [Metrics for stream join operator](#streamjoinoperators-custommetrics). |
| `transformWithState` | [Metrics for `transformWithState` operator](#transformwithstate-custommetrics). |

### RocksDB state store custom metrics

Information collected from RocksDB capturing metrics about its performance and operations with respect to the stateful values it maintains for the Structured Streaming job. For more information, see [Configure RocksDB state store on Azure Databricks](<../../07_Data_Engineering/rocksdb_state_store.md>).

| Fields | Description |
| --- | --- |
| `customMetrics.rocksdbBytesCopied` | The number of bytes copied as tracked by the RocksDB File Manager. |
| `customMetrics.rocksdbCommitCheckpointLatency` | The time in milliseconds taking a snapshot of native RocksDB and write it to a local directory. |
| `customMetrics.rocksdbCompactLatency` | The time in milliseconds compacting (optional) during the checkpoint commit. |
| `customMetrics.rocksdbCommitCompactLatency` | The compaction time during commit, in milliseconds. |
| `customMetrics.rocksdbCommitFileSyncLatencyMs` | The time in milliseconds syncing the native RocksDB snapshot to external storage (the checkpoint location). |
| `customMetrics.rocksdbCommitFlushLatency` | The time in milliseconds flushing the RocksDB in-memory changes to the local disk. |
| `customMetrics.rocksdbCommitPauseLatency` | The time in milliseconds stopping the background worker threads as part of the checkpoint commit, such as for compaction. |
| `customMetrics.rocksdbCommitWriteBatchLatency` | The time in milliseconds applying the staged writes in in-memory structure (`WriteBatch`) to native RocksDB. |
| `customMetrics.rocksdbFilesCopied` | The number of files copied as tracked by the RocksDB File Manager. |
| `customMetrics.rocksdbFilesReused` | The number of files reused as tracked by the RocksDB File Manager. |
| `customMetrics.rocksdbGetCount` | The number of `get` calls (does not include `gets` from `WriteBatch` - in-memory batch used for staging writes). |
| `customMetrics.rocksdbGetLatency` | The average time in nanoseconds for the underlying native `RocksDB::Get` call. |
| `customMetrics.rocksdbReadBlockCacheHitCount` | The count of cache hits from the block cache in RocksDB. |
| `customMetrics.rocksdbReadBlockCacheMissCount` | The count of the block cache misses in RocksDB. |
| `customMetrics.rocksdbSstFileSize` | The size of all Static Sorted Table (SST) files in the RocksDB instance. |
| `customMetrics.rocksdbTotalBytesRead` | The number of uncompressed bytes read by `get` operations. |
| `customMetrics.rocksdbTotalBytesWritten` | The total number of uncompressed bytes written by `put` operations. |
| `customMetrics.rocksdbTotalBytesReadThroughIterator` | The total number of bytes of uncompressed data read using an iterator. Some stateful operations (for example, timeout processing in `FlatMapGroupsWithState` and watermarking) require reading data into Azure Databricks through an iterator. |
| `customMetrics.rocksdbTotalBytesReadByCompaction` | The number of bytes that the compaction process reads from the disk. |
| `customMetrics.rocksdbTotalBytesWrittenByCompaction` | The total number of bytes the compaction process writes to the disk. |
| `customMetrics.rocksdbTotalCompactionLatencyMs` | The time in milliseconds for RocksDB compactions, including background compactions and the optional compaction initiated during the commit. |
| `customMetrics.rocksdbTotalFlushLatencyMs` | The total flush time, including background flushing. Flush operations are processes by which the `MemTable` is flushed to storage once it's full. `MemTables` are the first level where data is stored in RocksDB. |
| `customMetrics.rocksdbZipFileBytesUncompressed` | The size in bytes of the uncompressed zip files as reported by the File Manager. The File Manager manages the physical SST file disk space utilization and deletion. |
| `customMetrics.SnapshotLastUploaded.partition_<partition-id>_<state-store-name>` | The most recent version of the RocksDB snapshot saved to the checkpoint location. A value of "-1" indicates that no snapshot has ever been saved. Since snapshots are specific to each state store instance, this metric applies to a particular partition ID and state store name. |
| `customMetrics.rocksdbPutLatency` | The total put call latency. |
| `customMetrics.rocksdbPutCount` | The number of put calls. |
| `customMetrics.rocksdbWriterStallLatencyMs` | The writer wait time for compaction or flush to finish. |
| `customMetrics.rocksdbTotalBytesWrittenByFlush` | The total bytes written by flush |
| `customMetrics.rocksdbPinnedBlocksMemoryUsage` | The memory usage for pinned blocks |
| `customMetrics.rocksdbNumInternalColFamiliesKeys` | The number of internal keys for internal column families |
| `customMetrics.rocksdbNumExternalColumnFamilies` | The number of external column families |
| `customMetrics.rocksdbNumInternalColumnFamilies` | The number of internal column families |

### HDFS state store custom metrics

Information collected about HDFS state store provider behaviors and operations.

| Fields | Description |
| --- | --- |
| `customMetrics.stateOnCurrentVersionSizeBytes` | The estimated size of state only on current version. |
| `customMetrics.loadedMapCacheHitCount` | The count of cache hit on states cached in provider. |
| `customMetrics.loadedMapCacheMissCount` | The count of cache miss on states cached in provider. |
| `customMetrics.SnapshotLastUploaded.partition_<partition-id>_<state-store-name>` | The last uploaded version of the snapshot for a specific state store instance. |

### Deduplication custom metrics

Information collected about deduplication behaviors and operations.

| Fields | Description |
| --- | --- |
| `customMetrics.numDroppedDuplicateRows` | The number of duplicate rows dropped. |
| `customMetrics.numRowsReadDuringEviction` | The number of state rows read during state eviction. |

### Aggregation custom metrics

Information collected about aggregation behaviors and operations.

| Fields | Description |
| --- | --- |
| `customMetrics.numRowsReadDuringEviction` | The number of state rows read during state eviction. |

### Stream join custom metrics

Information collected about stream join behaviors and operations.

| Fields | Description |
| --- | --- |
| `customMetrics.skippedNullValueCount` | The number of skipped `null` values, when `spark.sql.streaming.stateStore.skipNullsForStreamStreamJoins.enabled` is set to `true`. |

### transformWithState custom metrics

Information collected about `transformWithState` (TWS) behaviors and operations. For more details on `transformWithState`, see [Build a custom stateful application with `transformWithState`](<../stateful_applications/_index.md>).

| Fields | Description |
| --- | --- |
| `customMetrics.initialStateProcessingTimeMs` | Number of milliseconds taken to process all initial state. |
| `customMetrics.numValueStateVars` | Number of value state variables. Also present for `transformWithStateInPandas`. |
| `customMetrics.numListStateVars` | Number of list state variables. Also present for `transformWithStateInPandas`. |
| `customMetrics.numMapStateVars` | Number of map state variables. Also present for `transformWithStateInPandas`. |
| `customMetrics.numDeletedStateVars` | Number of deleted state variables. Also present for `transformWithStateInPandas`. |
| `customMetrics.timerProcessingTimeMs` | Number of milliseconds taken to process all timers. |
| `customMetrics.numRegisteredTimers` | Number of registered timers. Also present for `transformWithStateInPandas`. |
| `customMetrics.numDeletedTimers` | Number of deleted timers. Also present for `transformWithStateInPandas`. |
| `customMetrics.numExpiredTimers` | Number of expired timers. Also present for `transformWithStateInPandas`. |
| `customMetrics.numValueStateWithTTLVars` | Number of value state variables with TTL. Also present for `transformWithStateInPandas`. |
| `customMetrics.numListStateWithTTLVars` | Number of list state variables with TTL. Also present for `transformWithStateInPandas`. |
| `customMetrics.numMapStateWithTTLVars` | Number of map state variables with TTL. Also present for `transformWithStateInPandas`. |
| `customMetrics.numValuesRemovedDueToTTLExpiry` | Number of values removed due to TTL expiry. Also present for `transformWithStateInPandas`. |
| `customMetrics.numValuesIncrementallyRemovedDueToTTLExpiry` | Number of values incrementally removed due to TTL expiry. |
