---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/10_DataFrameReader_options_State_stor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameReader options - State store

[← DataFrameReader options - Parquet](<09_DataFrameReader_options_Parquet.md>) · [DataFrameReader options - Text →](<11_DataFrameReader_options_Text.md>) · section 10/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use these options with `spark.read.format("statestore")` or the `read_statestore` table-valued function to read Structured Streaming state data. See [Read Structured Streaming state information](<../read_state.md>).

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `batchId` | Latest batch ID | Positive integers or `0` | The target batch to read from. Use to query an earlier state of the query. The batch must be committed but not yet cleaned up. |
| `operatorId` | `0` | Positive integers or `0` | The target operator to read from. Use when the query has multiple stateful operators. |
| `storeName` | `DEFAULT` | Any string | The target state store name to read from. Use when the stateful operator has multiple state store instances. You must specify either `storeName` or `joinSide` for a stream-stream join, but not both. |
| `joinSide` | None | `left`, `right` | The target side to read from for a stream-stream join. You must specify either `storeName` or `joinSide` for a stream-stream join, but not both. |
| `snapshotStartBatchId` | None | Positive integers or `0` | The batch ID of the snapshot to use as the starting point when reading state. The reader rebuilds state by replaying changes from this snapshot until `batchId`. Useful when a snapshot is corrupted. Must specify together with `snapshotPartitionId`. Cannot use with `readChangeFeed`. Supports the HDFS-backed state store and the RocksDB state store with changelog checkpointing enabled. Available in Databricks Runtime 15.4 LTS and above. |
| `snapshotPartitionId` | None | Positive integers or `0` | If specified, the query only reads this partition. Must specify together with `snapshotStartBatchId`. Cannot use with `readChangeFeed`. Available in Databricks Runtime 15.4 LTS and above. |
| `readChangeFeed` | `false` | `true`, `false` | When `true`, returns state changes across a specified range of batches between `changeStartBatchId` and `changeEndBatchId`. Requires `changeStartBatchId`. Cannot use with `joinSide`, `batchId`, `snapshotStartBatchId`, or `snapshotPartitionId`. Available in Databricks Runtime 16.4 LTS and above. For details, see [Read Structured Streaming state changes](<../read_state.md#state-changes>). |
| `changeStartBatchId` | None | Positive integers or `0` | The starting batch ID for the change feed range. Required when `readChangeFeed` is `true`. Only applies when `readChangeFeed` is set to `true`. Available in Databricks Runtime 16.4 LTS and above. |
| `changeEndBatchId` | Latest batch ID | Positive integers or `0` | The ending batch ID for the change feed range. Must be greater than or equal to `changeStartBatchId`. Only applies when `readChangeFeed` is set to `true`. Available in Databricks Runtime 16.4 LTS and above. |
| `stateVarName` | None | Any string | The state variable name to read. The state variable name is the unique name of each variable within the `init` function of a `StatefulProcessor` used by the `transformWithState` operator. Required when you use the `transformWithState` operator. Available in Databricks Runtime 16.4 LTS and above. |
| `readRegisteredTimers` | `false` | `true`, `false` | When `true`, reads registered timers used by the `transformWithState` operator. Only applies to the `transformWithState` operator. Available in Databricks Runtime 16.4 LTS and above. |
| `flattenCollectionTypes` | `true` | `true`, `false` | When `true`, flattens the records returned for map and list state variables. When `false`, returns records as a Spark SQL `Array` or `Map`. Only applies to the `transformWithState` operator. Available in Databricks Runtime 16.4 LTS and above. |
