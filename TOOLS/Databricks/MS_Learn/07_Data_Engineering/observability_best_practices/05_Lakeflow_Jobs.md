---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/observability_best_practices/05_Lakeflow_Jobs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/observability-best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Observability in Azure Databricks for jobs, Lakeflow pipelines, and Lakeflow Connect - Lakeflow Jobs

[← Lakeflow pipelines](<04_Lakeflow_pipelines.md>) · [overview ↑](<_index.md>) · section 5/5 of [Observability in Azure Databricks for jobs, Lakeflow pipelines, and Lakeflow Connect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Monitor streaming workloads in Lakeflow Jobs, Lakeflow pipelines, and Lakeflow Connect: key metrics, event log queries, cost tracking, and log export.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/observability-best-practices](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/observability-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can monitor streaming queries in jobs through the Streaming Query Listener.

Attach a listener to the Spark session to enable the Streaming Query Listener in Azure Databricks. This listener monitors the progress and metrics of your streaming queries. It can be used to push metrics to external monitoring tools or log them for further analysis.

### Example: Export metrics to external monitoring tools

Note

This is available in Databricks Runtime 11.3 LTS and above for Python and Scala.

You can export streaming metrics to external services for alerting or dashboarding by using the `StreamingQueryListener` interface.

Here is a basic example of how to implement a listener:

```python
from pyspark.sql.streaming import StreamingQueryListener

class MyListener(StreamingQueryListener):
   def onQueryStarted(self, event):
       print("Query started: ", event.id)

   def onQueryProgress(self, event):
       print("Query made progress: ", event.progress)

   def onQueryTerminated(self, event):
       print("Query terminated: ", event.id)

spark.streams.addListener(MyListener())
```

### Example: Use query listener within Azure Databricks

Below is an example of a StreamingQueryListener event log for a Kafka to Delta Lake streaming query:

```json
{
  "id": "210f4746-7caa-4a51-bd08-87cabb45bdbe",
  "runId": "42a2f990-c463-4a9c-9aae-95d6990e63f4",
  "timestamp": "2024-05-15T21:57:50.782Z",
  "batchId": 0,
  "batchDuration": 3601,
  "numInputRows": 20,
  "inputRowsPerSecond": 0.0,
  "processedRowsPerSecond": 5.55401277422938,
  "durationMs": {
    "addBatch": 1544,
    "commitBatch": 686,
    "commitOffsets": 27,
    "getBatch": 12,
    "latestOffset": 577,
    "queryPlanning": 105,
    "triggerExecution": 3600,
    "walCommit": 34
  },
  "stateOperators": [
    {
      "operatorName": "symmetricHashJoin",
      "numRowsTotal": 20,
      "numRowsUpdated": 20,
      "allUpdatesTimeMs": 473,
      "numRowsRemoved": 0,
      "allRemovalsTimeMs": 0,
      "commitTimeMs": 277,
      "memoryUsedBytes": 13120,
      "numRowsDroppedByWatermark": 0,
      "numShufflePartitions": 5,
      "numStateStoreInstances": 20,
      "customMetrics": {
        "loadedMapCacheHitCount": 0,
        "loadedMapCacheMissCount": 0,
        "stateOnCurrentVersionSizeBytes": 5280
      }
    }
  ],
  "sources": [
    {
      "description": "KafkaV2[Subscribe[topic-1]]",
      "numInputRows": 10,
      "inputRowsPerSecond": 0.0,
      "processedRowsPerSecond": 2.77700638711469,
      "metrics": {
        "avgOffsetsBehindLatest": "0.0",
        "estimatedTotalBytesBehindLatest": "0.0",
        "maxOffsetsBehindLatest": "0",
        "minOffsetsBehindLatest": "0"
      }
    },
    {
      "description": "DeltaSource[file:/tmp/spark-1b7cb042-bab8-4469-bb2f-733c15141081]",
      "numInputRows": 10,
      "inputRowsPerSecond": 0.0,
      "processedRowsPerSecond": 2.77700638711469,
      "metrics": {
        "numBytesOutstanding": "0",
        "numFilesOutstanding": "0"
      }
    }
  ]
}
```

For more examples, see: [Examples](<../../22_Apache_Spark/stream_monitoring/_index.md>).

## Query progress metrics

Query progress metrics are essential for monitoring the performance and health of your streaming queries. These metrics include the number of input rows, processing rates, and various durations related to the query execution. You can observe these metrics by attaching a `StreamingQueryListener` to the Spark session. The listener emits events containing these metrics at the end of each streaming epoch.

For example, you can access metrics using the `StreamingQueryProgress.observedMetrics` map in the listener's `onQueryProgress` method. This allows you to track and analyze the performance of your streaming queries in real-time.

```python
class MyListener(StreamingQueryListener):
   def onQueryProgress(self, event):
       print("Query made progress: ", event.progress.observedMetrics)
```
