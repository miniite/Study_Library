---
id: "TOOLS/Databricks/MS_Learn/18_Compute/long_spark_stage_io"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/long-spark-stage-io"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark stage high I/O

**Learn page** · `troubleshooting` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/long-spark-stage-io)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the Spark UI stage I/O stats to tell whether a long Spark stage is bound by high input, high output, or high shuffle, and what to do about each.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/long-spark-stage-io](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/long-spark-stage-io); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A stage might be slow because it processes more data than the cluster can read, write, or shuffle in the time available. To fix an I/O bound stage:

- Reduce the amount of data the stage processes.
- Speed up how the stage reads and writes data.
- Add compute capacity.

Use this page after you rule out [skew and spill](<long_spark_stage_page.md>) in the longest stage. The stage's I/O columns show whether the stage is I/O bound and, if so, whether the bottleneck is input, output, or shuffle.

Review the I/O columns for the longest stage:

![Long Stage I/O](<../_media/long_stage_io_2c2cc9_45d89a.jpeg>)

## What is high I/O?

Each CPU core can read and write about 3 MB per second. To check whether a stage's I/O is high, compare its throughput per core with that rate:

1. Find the highest value in the stage's I/O columns.
2. Divide that value by the total number of CPU cores across all workers.
3. Divide the result by the stage duration in seconds.

If the result is around 3 MB per second, the stage might be I/O bound.

## High input

If the Input column is large, the stage spends a lot of time reading data. To find which table or files the stage reads, see [Identify an expensive read in the SQL DAG](<spark_dag_expensive_read.md>). Then try these approaches to speed up reads:

- Store the data in [Delta](<../21_Tables/delta/_index.md>) tables.
- Use [liquid clustering](<../21_Tables/clustering/_index.md>) to improve [data skipping](<../21_Tables/data_skipping.md>).
- Enable [Photon](<photon.md>), which can speed up reads, especially for wide tables.
- Make the query more selective so that it reads less data.
- Reconsider the data layout so that data skipping is more effective.
- If the stage reads the same data multiple times, use the [disk cache](<../21_Tables/disk_cache.md>).
- If the stage runs a join, check whether [dynamic file pruning](<../21_Tables/dynamic_file_pruning.md>) applies.
- Increase the [size of the cluster](<cluster_config_best_practices/_index.md>) or use [serverless compute](<serverless.md>).

## High output

If the Output column is large, the stage spends a lot of time writing data. Try these approaches:

- Reduce rewrites. To check whether the stage rewrites data, see [Determine if Spark is rewriting too many files](<spark_rewriting_data.md>). If the stage rewrites a lot of data:
  - If the write is a merge, [optimize the merge](<../21_Tables/best_practices.md>).
  - Use [deletion vectors](<../21_Tables/deletion_vectors.md>) to mark existing rows as removed or changed without rewriting the Parquet file.
- Enable [Photon](<photon.md>), which can speed up writes.
- Increase the [size of the cluster](<cluster_config_best_practices/_index.md>) or use [serverless compute](<serverless.md>).

## High shuffle

If the Shuffle Read or Shuffle Write column is large, the stage spends a lot of time shuffling data between executors for joins or aggregations. To reduce shuffle time, Databricks recommends setting `spark.sql.shuffle.partitions` to `auto` so that Spark sets the number of shuffle partitions based on the query plan and input data size. See [AQE configuration](<../21_Tables/aqe/04_Configuration.md#configuration>).

## No high I/O

If none of the I/O columns are large, the stage is slow for another reason. To find the cause, see [Slow Spark stage with little I/O](<slow_spark_stage_low_io.md>).
