---
id: "TOOLS/Databricks/MS_Learn/18_Compute/small_spark_jobs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/small-spark-jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Many small Spark jobs

**Learn page** · `troubleshooting` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/small-spark-jobs)

<!-- explainer:start -->
> **From Microsoft Learn** - Many small Spark jobs that run one at a time leave the cluster idle. Speed them up by running operations in parallel and right-sizing the compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/small-spark-jobs](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/small-spark-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If the jobs timeline shows many short jobs that run one after another, the workload might be running many operations on small data, less than 10 GB. Each operation takes only a few seconds, but the time and the fixed overhead per operation add up. When small jobs run one at a time, much of the cluster might sit idle, so you pay for compute you don't use.

Use this page when the [jobs timeline](<jobs_timeline.md>) shows mostly small jobs. If the timeline shows a different pattern, see the page for that pattern:

- [Diagnosing a long job in Spark](<long_spark_stage.md>)
- [Gaps between Spark jobs](<spark_job_gaps.md>)

## Run operations in parallel

The best way to speed up small jobs is to run multiple operations in parallel. Use one of these approaches:

- **Use Lakeflow pipelines.** Databricks recommends using [Lakeflow pipelines](<../07_Data_Engineering/ldp.md>), which run operations in parallel automatically.
- **Use multi-task jobs.** Separate the operations into multiple notebooks, and run them in parallel on the same cluster with [multi-task jobs](<../07_Data_Engineering/configure_task/_index.md>).
- **Use a SQL warehouse.** If all the queries are written in SQL, run them on a [SQL warehouse](<sql_warehouse.md>). SQL warehouses are designed to run many queries in parallel.
- **Use a `For each` task.** [Parameterize](<../20_Notebooks/widgets/_index.md>) the notebook, and use a [`For each` task](<../07_Data_Engineering/for_each.md>) to run it multiple times in parallel. Set **Concurrency** to control the level of parallelism. This approach works well with [serverless compute](<serverless.md>).

## Right-size the compute

If you can't parallelize the operations, small operations on small data don't benefit from many workers. Use a smaller cluster or [single-node compute](<configure/_index.md>), or run the workload on [serverless compute](<serverless.md>) so you don't manage cluster size yourself.
