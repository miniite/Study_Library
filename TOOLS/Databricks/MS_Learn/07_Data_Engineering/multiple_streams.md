---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/multiple_streams"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/multiple-streams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run multiple Structured Streaming queries on the same cluster

**Learn page** · `best-practice` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/multiple-streams)

<!-- explainer:start -->
> **From Microsoft Learn** - Run multiple concurrent Structured Streaming queries on one Azure Databricks cluster: size the driver and executors, use scheduler pools, and manage stateful query bottlenecks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/multiple-streams](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/multiple-streams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Many customers run multiple Structured Streaming queries on the same Azure Databricks cluster. Although this pattern is supported, Databricks recommends limiting the number of queries per cluster to avoid scaling issues and performance bottlenecks. On serverless compute, Azure Databricks manages scaling automatically, so these considerations are handled for you. If you are using classic compute, where you control driver and executor sizing, this page describes the key bottlenecks to keep in mind and ways to address them.

Note

Databricks recommends using Lakeflow pipelines for new streaming workloads, which manage infrastructure complexity automatically. See [Spark Declarative Pipelines on Lakeflow](<ldp.md>).

## When to use multiple queries on the same cluster

Running multiple streaming queries on the same cluster reduces infrastructure costs, especially when you have many small streams that don't each require dedicated compute. The key tradeoff is shared failure: if the cluster fails, every stream on it fails. For mission-critical pipelines, that shared failure mode is often unacceptable.

For workloads that mix critical and non-critical streams, Databricks recommends the following:

- Assign each stream a priority based on its business impact.
- Place mission-critical streams on dedicated clusters, even at higher cost.
- Co-locate lower-priority streams to share compute and reduce cost.

## Driver sizing

The driver is a shared resource. Multiple queries share the same CPU, memory, DAG scheduler, task scheduler, and driver-side UDF execution (for example, `foreachBatch`). When running many concurrent streams, watch for these specific bottlenecks beyond standard CPU and memory provisioning:

- **Auto Loader overhead**: If your streams use Auto Loader, file discovery and directory listing increase driver pressure.
- **OS-level resource limits (open files)**: Running a high volume of file-based streams (such as `FileStreamSource` or Auto Loader) simultaneously on a single driver can exhaust user-level open file descriptor limits, which can cause random stream failures.
- **Listener bus backpressure**: A high number of concurrent streaming queries can cause backpressure on the single Spark session's `StreamingQueryListener` bus. All events (including `onQueryIdle`) are sent to this single bus, and a large event backlog can severely delay asynchronous `onQueryProgress` handlers and affect cluster stability.
- **Expensive driver operations**: Avoid calling `collect()` or other expensive DataFrame operations on the driver unless absolutely necessary, to avoid materializing large result sets and causing out-of-memory (OOM) errors.

### Troubleshoot driver contention

If you are experiencing driver crashes due to OOM or contention issues:

1. Monitor driver metrics in the Spark UI. If you see high CPU, memory, or disk usage, adjust driver sizing in the cluster compute settings.
2. If issues persist, verify that your code is not running memory-intensive operations or UDFs on the driver.
3. If you cannot scale the driver vertically any further, Databricks strongly recommends splitting your jobs across multiple clusters to bypass these shared-node scaling bottlenecks.

## Executor sizing

With multiple queries running on the same cluster, all queries share task slots on the executors. Stages from one query can occupy available slots, leading to delays and starvation for other queries. Spark uses a 1:1 mapping between task slots and available cores. Make sure that enough cores are available if queries need to run concurrently.

In general, executors might perform more memory-intensive operations than the driver node. Tune the executor JVM and off-heap memory allocation parameters if needed to handle your application load. Ensure that executor nodes are sized appropriately in terms of CPU, memory, and disk space and scale vertically if needed. If vertical scaling is not possible, consider adding additional worker nodes to the cluster.

Note

Some of these changes might require restarting the cluster to take effect.

### Use scheduler pools

You can configure scheduler pools to assign compute capacity to queries when running multiple streaming queries from the same source code.

By default, all queries started in a notebook run in the same fair scheduling pool. Apache Spark jobs generated by triggers from all of the streaming queries in a notebook run one after another in "first in, first out" (FIFO) order. This can cause unnecessary delays in the queries, because they aren't efficiently sharing the cluster resources.

Scheduler pools allow you to declare which Structured Streaming queries share compute resources.

The following example assigns `query1` to a dedicated pool, whereas `query2` and `query3` share a scheduler pool.

Note

Databricks recommends moving away from `spark.sparkContext` as it is not compatible with Databricks serverless compute architecture. Use `spark` (SparkSession) directly instead. Scheduler pools are a classic-compute concept; on serverless, Databricks manages scaling and resource allocation automatically.

```python
# Run streaming query1 in scheduler pool1
spark.sparkContext.setLocalProperty("spark.scheduler.pool", "pool1")
df.writeStream.queryName("query1").toTable("table1")

# Run streaming query2 in scheduler pool2
spark.sparkContext.setLocalProperty("spark.scheduler.pool", "pool2")
df.writeStream.queryName("query2").toTable("table2")

# Run streaming query3 in scheduler pool2
spark.sparkContext.setLocalProperty("spark.scheduler.pool", "pool2")
df.writeStream.queryName("query3").toTable("table3")
```

Note

The local property configuration must be in the same notebook cell where you start your streaming query.

For more information about fair scheduler pools, see the [Apache Spark fair scheduler documentation](https://spark.apache.org/docs/latest/job-scheduling.html#fair-scheduler-pools).

## Stateful query considerations

For stateful queries running on the same cluster, keep the following in mind:

- **Use RocksDB as the state store provider** to avoid OOM issues and GC pauses. RocksDB is the default state store provider in Databricks Runtime 17.3 and above. See [Configure RocksDB state store on Azure Databricks](<rocksdb_state_store.md>).
- **Tune shuffle partitions** for your application requirements. For stateful stages, Spark schedules tasks proportional to the number of shuffle partitions.
- **Cap RocksDB memory usage** on a per-node basis to avoid OOM errors from off-heap memory usage. This is handled automatically in Databricks Runtime 17.3 and above, but requires manual configuration on earlier releases. See [Cap RocksDB memory usage](<rocksdb_state_store.md#bounded-memory>).
- **Avoid packing too many partitions on the same executor node.** Maintenance operations on the state store, including snapshot upload and cleanup, run on a per-node basis. Assigning too many partitions to one executor node can cause maintenance starvation and longer recovery times due to fewer full snapshots being available.
