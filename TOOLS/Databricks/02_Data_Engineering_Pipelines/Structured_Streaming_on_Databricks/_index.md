---
id: "TOOLS/Databricks/02_Data_Engineering_Pipelines/Structured_Streaming_on_Databricks"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Structured Streaming on Databricks

**L4 Advanced** · [↑ Data Engineering Pipelines on Databricks](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Structured Streaming on Databricks processes unbounded data as incremental micro-batches against Delta tables, with checkpoints for fault tolerance, triggers to control cost and latency, and watermarks for late data.

### 1. The big picture
Streaming here means *incremental processing*, not necessarily sub-second latency. You write the query as if on a static DataFrame; Spark runs it repeatedly on new data. Delta is both a first-class source and sink, so streaming and batch share tables. Databricks adds Auto Loader, Kafka/Kinesis/Event Hubs connectors, optimised writes and managed pipelines (DLT).

### 2. Core concepts and vocabulary
- **Source / sink** — input (files, Kafka, Delta) and output (Delta, Kafka, foreachBatch).
- **Micro-batch** — a bounded slice of the stream processed per trigger.
- **Trigger** — `processingTime`, `availableNow`, or `realTime`-style continuous options.
- **Checkpoint** — stored offsets and state enabling restart without loss/duplication.
- **Output mode** — `append`, `update`, `complete`.
- **Stateful operation** — aggregation, dedupe, stream-stream join that keeps state.
- **Watermark** — max lateness tolerated for event-time operations; lets state be dropped.
- **Event time vs processing time** — when it happened vs when it was processed.
- **State store** — RocksDB-backed state (recommended on Databricks).

### 3. How it works, step by step
1. Define a streaming read (`readStream`) and transformations.
2. Define the sink with `writeStream`, a `checkpointLocation`, output mode and trigger.
3. Start the query: Spark determines the new offsets, runs a micro-batch, writes output.
4. After success it commits offsets and state to the checkpoint.
5. On failure the query restarts from the checkpoint; Delta's idempotent commits prevent duplicates.
6. With watermarks, windows close once the watermark passes, emitting final results and discarding old state.
7. Monitor via the streaming dashboard: input rate, processing rate, batch duration, state size.

### 4. Worked example
```python
from pyspark.sql import functions as F

events = (spark.readStream.format("kafka")
    .option("kafka.bootstrap.servers", "broker:9092")
    .option("subscribe", "clicks").option("startingOffsets", "latest").load()
    .select(F.from_json(F.col("value").cast("string"), "user STRING, ts TIMESTAMP, url STRING").alias("e"))
    .select("e.*"))

agg = (events.withWatermark("ts", "10 minutes")
       .groupBy(F.window("ts", "5 minutes"), "url").count())

(agg.writeStream.format("delta").outputMode("append")
    .option("checkpointLocation", "/Volumes/main/chk/clicks_5m")
    .trigger(processingTime="1 minute")
    .toTable("main.gold.clicks_5m"))
```
Reading it: counts per 5-minute window are emitted only after the watermark (max event time minus 10 minutes) passes the window end, so late events up to 10 minutes are included and older ones dropped. Append mode requires this finality.

### 5. Under the hood
The engine is micro-batch: each batch is a normal Spark job over the offset range. State for aggregations sits in executors' state stores, checkpointed incrementally to storage; RocksDB keeps state off-heap for large volumes. Watermark = max observed event time − delay; it advances per batch, not per record. For Delta sources, offsets are table versions/file indices; rate limits control batch size. Schema or logic changes in stateful queries usually require a new checkpoint.

### 6. Performance and design implications
- Use `availableNow` for scheduled incremental loads to save compute.
- Set `maxOffsetsPerTrigger`/`maxFilesPerTrigger` to size batches.
- Keep state bounded with watermarks; unbounded state eventually fails the job.
- Tune shuffle partitions (default 200) to the stream's size; AQE does not apply the same way to stateful streams.
- Avoid tiny triggers on Delta without compaction.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `checkpointLocation` | recovery | always |
| `trigger(processingTime / availableNow)` | cadence | latency vs cost |
| `withWatermark` | late data bound | windows, dedupe, joins |
| `dropDuplicatesWithinWatermark` | stateful dedupe | duplicated events |
| RocksDB state store config | large state | big aggregations |
| `maxOffsetsPerTrigger` | rate limit | Kafka backfill |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Continuous freshness needed | Daily batch is sufficient — use availableNow/batch |
| Event-time aggregations with bounded lateness | Unbounded lateness (state grows) |
| Delta-to-Delta chaining | Millisecond latency requirements |

### 9. Common mistakes
- No watermark on aggregations → state grows forever → add watermark.
- Reusing checkpoint after changing logic → errors or wrong results → new checkpoint.
- Using `complete` mode on large aggregates → rewrites everything → use append/update.
- Always-on cluster for hourly data → cost → `availableNow` job.
- Ignoring backlog metrics → falling behind unnoticed → alert on input vs processing rate.

### 10. 🎯 Interview kit
**30-second answer:** Structured Streaming runs the same DataFrame logic incrementally in micro-batches, using checkpoints for exactly-once recovery with Delta, triggers for cost/latency, and watermarks to bound state and handle late data.

**Structure a longer answer:** clarify latency → source/sink → state and watermark → trigger and cost → failure and monitoring.

**Likely follow-ups:** *What is a watermark?* *Output modes?* *Exactly-once?*

**Signals interviewers look for:** state management understanding.

### 11. Check yourself
- [ ] Write a windowed aggregation with watermark.
- [ ] Explain how late data is handled.
- [ ] Choose a trigger for hourly vs seconds latency.
- [ ] Describe what the checkpoint contains.
<!-- explainer:end -->

## References

- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Batch and Real-Time Processing in Databricks › Learning Structured Streaming in Azure Databricks
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Processing Incremental Data › Structured Streaming Guarantees
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Batch and Real-Time Processing in Databricks › Summary
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Batch and Real-Time Processing in Databricks › Structured Streaming concepts
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Architecting Your Lakehouse › For Delta Lake and Spark Structured Streaming
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Processing Incremental Data › Chapter 5. Processing Incremental Data
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Processing Incremental Data › Exactly-once semantics
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Part 4 Spark Applications › Part 4: Spark Applications
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Introducing Structured Streaming
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Structured Streaming in Spark

