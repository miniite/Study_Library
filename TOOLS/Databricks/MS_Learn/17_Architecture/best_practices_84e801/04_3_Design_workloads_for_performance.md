---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_84e801/04_3_Design_workloads_for_performance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for performance efficiency - 3. Design workloads for performance - Use parallel computation where it is beneficial

[← 3. Design workloads for performance - Understand your data ingestion and access patterns](<03_3_Design_workloads_for_performance.md>) · [3. Design workloads for performance - Analyze the whole chain of execution →](<05_3_Design_workloads_for_performance.md>) · section 4/19 of [Best practices for performance efficiency](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/19)** - Best practices for performance efficiency on Azure Databricks: scale vertically and horizontally, right-size compute, cache data, and tune queries for throughput.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Time to value is an important dimension when working with data. While many use cases can be easily implemented on a single machine (small data, few and simple computational steps), there are often use cases that need to process large data sets, have long run times due to complicated algorithms, or need to be repeated 100s and 1000s of times.

The cluster environment of the Databricks platform is a great environment for efficiently distributing these workloads. It automatically parallelizes SQL queries across all nodes of a cluster and it provides libraries for [Python](<../../22_Apache_Spark/dataframes/_index.md>) and [Scala](<../../22_Apache_Spark/dataframes/_index.md>) to do the same. Under the hood, the engines Apache Spark and Photon engines analyze the queries, determine the optimal way of parallel execution, and manage the distributed execution in a resilient way.

In the same way as batch tasks, [Structured Streaming](<../../22_Apache_Spark/concepts.md>) distributes streaming jobs across the cluster for best performance.

One of the easiest ways to use parallel computing is with [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>). You declare a job's tasks and dependencies in SQL or Python, and then Lakeflow pipelines handle execution planning, efficient infrastructure setup, job execution, and monitoring.

For data scientists, [pandas](https://pandas.pydata.org/) is a Python package that provides easy-to-use data structures and data analysis tools for the Python programming language. However, Pandas does not scale out to big data. [Pandas API on Spark](<../../22_Apache_Spark/pandas_on_spark.md>) fills this gap by providing pandas equivalent APIs that work on Apache Spark.

In addition, the platform comes with parallelized machine learning algorithms in the standard machine learning library [MLlib](https://spark.apache.org/docs/latest/ml-guide.html). It supports out-of-the-box multi-GPU usage. Deep learning can also be parallelized using [DeepSpeed Distributor](<../../15_Machine_learning/deepspeed.md>) or [TorchDistributor](<../../15_Machine_learning/spark_pytorch_distributor.md>).
