---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/stream_monitoring/04_stateOperators_object"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitoring Structured Streaming queries on Azure Databricks - stateOperators object

[← StreamingQueryListener object metrics](<03_StreamingQueryListener_object_metr.md>) · [StateOperatorProgress.customMetrics object →](<05_StateOperatorProgress_customMetric.md>) · section 4/12 of [Monitoring Structured Streaming queries on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/12)** - Learn how to monitor Structured Streaming applications on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Object type**: `Array[StateOperatorProgress]`
The `stateOperators` object contains information about the stateful operations that are defined in the Structured Streaming job and the aggregations that are produced from them.

For more details on stream state operators, see [What is stateful streaming?](<../stateful_streaming.md>).

| Fields | Description |
| --- | --- |
| `stateOperators.operatorName` | The name of the stateful operator to which the metrics relate, such as `symmetricHashJoin`, `dedupe`, or `stateStoreSave`. |
| `stateOperators.numRowsTotal` | The total number of rows in state as a result of a stateful operator or aggregation. |
| `stateOperators.numRowsUpdated` | The total number of rows updated in state as a result of a stateful operator or aggregation. |
| `stateOperators.allUpdatesTimeMs` | This metric is currently not measurable by Spark and is planned to be removed in future updates. |
| `stateOperators.numRowsRemoved` | The total number of rows removed from state as a result of a stateful operator or aggregation. |
| `stateOperators.allRemovalsTimeMs` | This metric is currently not measurable by Spark and is planned to be removed in future updates. |
| `stateOperators.commitTimeMs` | The time taken to commit all updates (puts and removes) and return a new version. |
| `stateOperators.memoryUsedBytes` | Memory used by the state store. |
| `stateOperators.numRowsDroppedByWatermark` | The number of rows that are considered too late to be included in a stateful aggregation. **Streaming aggregations only**: The number of rows dropped post-aggregation (not raw input rows). This number is not precise, but provides an indication that there is late data being dropped. |
| `stateOperators.numShufflePartitions` | The number of shuffle partitions for this stateful operator. |
| `stateOperators.numStateStoreInstances` | The actual state store instance that the operator has initialized and maintained. For many stateful operators, this is the same as the number of partitions. However, stream-stream joins initialize four state store instances per partition. |
| `stateOperators.customMetrics` | See [stateOperators.customMetrics](#stateoperators-custommetrics) in this topic for more details. |
