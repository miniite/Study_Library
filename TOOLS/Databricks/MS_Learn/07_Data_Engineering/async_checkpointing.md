---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/async_checkpointing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/async-checkpointing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Asynchronous state checkpointing for stateful queries

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/async-checkpointing)

<!-- explainer:start -->
> **From Microsoft Learn** - Asynchronous state checkpointing reduces end-to-end latency for stateful Structured Streaming queries bottlenecked on state updates, while preserving exactly-once fault-tolerance guarantees.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/async-checkpointing](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/async-checkpointing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Available in Databricks Runtime 10.4 LTS and above.

Asynchronous state checkpointing maintains exactly-once guarantees for streaming queries but can reduce overall latency for some Structured Streaming stateful workloads bottlenecked on state updates. This is accomplished by beginning to process the next micro-batch as soon as the computation of the previous micro-batch has been completed without waiting for state checkpointing to complete. The following table compares the tradeoffs for synchronous and asynchronous checkpointing:

| Characteristic | Synchronous checkpointing | Asynchronous checkpointing |
| --- | --- | --- |
| Latency | Higher latency for each micro-batch. | Reduced latency as micro-batches can overlap. |
| Restart | Fast recovery as only last batch needs to be re-run. | Higher restart delay as more than one micro-batch might need to be re-run. |

The following are streaming job characteristics that might benefit from asynchronous state checkpointing:

- Job has one or more stateful operations (e.g., aggregation, `flatMapGroupsWithState`, `mapGroupsWithState`, stream-stream joins)
- State checkpoint latency is one of the major contributors to overall batch execution latency. This information can be found in the [StreamingQueryProgress](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html#monitoring-streaming-queries) events. These events are found in log4j logs on Spark driver as well. Here is an example of streaming query progress and how to find the state checkpoint impact on the overall batch execution latency.
  - ```json
    {
       "id" : "2e3495a2-de2c-4a6a-9a8e-f6d4c4796f19",
       "runId" : "e36e9d7e-d2b1-4a43-b0b3-e875e767e1fe",
       "...",
       "batchId" : 0,
       "durationMs" : {
         "...",
         "triggerExecution" : 547730,
         "..."
       },
       "stateOperators" : [ {
         "...",
         "commitTimeMs" : 3186626,
         "numShufflePartitions" : 64,
         "..."
       }]
    }
    ```
  - State checkpoint latency analysis of above query progress event

    - Batch duration (`durationMs.triggerDuration`) is around 547 secs.
    - State store commit latency (`stateOperations[0].commitTimeMs`) is around 3,186 secs. Commit latency is aggregated across tasks containing a state store. In this case there are 64 such tasks (`stateOperators[0].numShufflePartitions`).
    - Each task containing state operator took an average of 50 sec (3,186/64) for checkpoint. This is an extra latency that is contributed to the batch duration. Assuming all 64 tasks are running concurrently, checkpoint step contributed around 9% (50 secs / 547 secs) of the batch duration. The percentage gets even higher when the max concurrent tasks is less than 64.

## Enable asynchronous state checkpointing

You must use the [RocksDB based state store](<rocksdb_state_store.md>) for asynchronous state checkpointing. Set the following configurations:

```scala
spark.conf.set(
  "spark.databricks.streaming.statefulOperator.asyncCheckpoint.enabled",
  "true"
)

spark.conf.set(
  "spark.sql.streaming.stateStore.providerClass",
  "com.databricks.sql.streaming.state.RocksDBStateStoreProvider"
)
```

## Limitations and requirements for asynchronous checkpointing

Note

Compute auto-scaling has limitations scaling down cluster size for Structured Streaming workloads. Databricks recommends using Spark Declarative Pipelines on Lakeflow with enhanced autoscaling for streaming workloads. See [Optimize Lakeflow pipeline cluster utilization with autoscaling](<auto_scaling.md>).

- Any failure in an asynchronous checkpoint at any one or more stores fails the query. In synchronous checkpointing mode, the checkpoint is executed as part of the task and Spark retries the task multiple times before failing the query. This mechanism is not present with asynchronous state checkpointing. Databricks recommends using continuous jobs for automatic retries on job failure. See [Run jobs continuously](<continuous.md>).
- Asynchronous checkpointing works best when the state store locations are not changed between micro-batch executions. Cluster resizing, in combination with asynchronous state checkpointing, might not work well because the state stores instance might get re-distributed as nodes are added or deleted as part of the cluster resizing event.
- Asynchronous state checkpointing is supported only in the RocksDB state store provider implementation. The default in-memory state store implementation does not support it.
