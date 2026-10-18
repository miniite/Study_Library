---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/stream_monitoring/02_Defining_observable_metrics_in_Str"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitoring Structured Streaming queries on Azure Databricks - Defining observable metrics in Structured Streaming

[← Distinguish Structured Streaming queries in the Spark UI + Push Structured Streaming metrics to external services](<01_Distinguish_Structured_Streaming_q.md>) · [StreamingQueryListener object metrics →](<03_StreamingQueryListener_object_metr.md>) · section 2/12 of [Monitoring Structured Streaming queries on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/12)** - Learn how to monitor Structured Streaming applications on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Observable metrics are named arbitrary aggregate functions that can be defined on a query (DataFrame). As soon as the execution of a DataFrame reaches a completion point (that is, finishes a batch query or reaches a streaming epoch), a named event is emitted that contains the metrics for the data processed since the last completion point.

You can observe these metrics by attaching a listener to the Spark session. The listener depends on the execution mode:

- **Batch mode**: Use `QueryExecutionListener`.

  `QueryExecutionListener` is called when the query completes. Access the metrics using the `QueryExecution.observedMetrics` map.
- **Streaming, or micro-batch**: Use `StreamingQueryListener`.

  `StreamingQueryListener` is called when the streaming query completes an epoch. Access the metrics using the `StreamingQueryProgress.observedMetrics` map. Azure Databricks does not support the `continuous` trigger mode for streaming.

For example:

### Scala

```scala
// Observe row count (rc) and error row count (erc) in the streaming Dataset
val observed_ds = ds.observe("my_event", count(lit(1)).as("rc"), count($"error").as("erc"))
observed_ds.writeStream.format("...").start()

// Monitor the metrics using a listener
spark.streams.addListener(new StreamingQueryListener() {
  override def onQueryProgress(event: QueryProgressEvent): Unit = {
    event.progress.observedMetrics.get("my_event").foreach { row =>
      // Trigger if the number of errors exceeds 5 percent
      val num_rows = row.getAs[Long]("rc")
      val num_error_rows = row.getAs[Long]("erc")
      val ratio = num_error_rows.toDouble / num_rows
      if (ratio > 0.05) {
        // Trigger alert
      }
    }
  }
})
```

### Python

```python
# Observe metric
observed_df = df.observe("metric", count(lit(1)).as("cnt"), count(col("error")).as("malformed"))
observed_df.writeStream.format("...").start()

# Define my listener.
class MyListener(StreamingQueryListener):
    def onQueryStarted(self, event):
        print(f"'{event.name}' [{event.id}] got started!")
    def onQueryProgress(self, event):
        row = event.progress.observedMetrics.get("metric")
        if row is not None:
            if row.malformed / row.cnt > 0.5:
                print("ALERT! Ouch! there are too many malformed "
                      f"records {row.malformed} out of {row.cnt}!")
            else:
                print(f"{row.cnt} rows processed!")
    def onQueryTerminated(self, event):
        print(f"{event.id} got terminated!")

# Add my listener.
spark.streams.addListener(MyListener())
```

## Map Unity Catalog, Delta Lake, and Structured Streaming metrics table identifiers

Structured Streaming metrics use the `reservoirId` field in several places for the unique identity of a Delta Lake table used as a source for a streaming query.

The `reservoirId` field maps the unique identifier stored by the Delta Lake table in the Delta transaction log. This ID **does not** map to the `tableId` value assigned by Unity Catalog and displayed in Catalog Explorer.

Use the following syntax to review the table identifier for a Delta Lake table. This works for Unity Catalog managed tables, Unity Catalog external tables, and all Hive metastore Delta Lake tables:

```sql
DESCRIBE DETAIL <table-name>
```

The `id` field displayed in the results is the identifier that maps to the `reservoirId` in the streaming metrics.
