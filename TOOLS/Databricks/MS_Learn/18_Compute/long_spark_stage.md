---
id: "TOOLS/Databricks/MS_Learn/18_Compute/long_spark_stage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/long-spark-stage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnosing a long job in Spark

**Learn page** · `troubleshooting` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/long-spark-stage)

<!-- explainer:start -->
> **From Microsoft Learn** - Find the longest stage of a slow Spark job in the Spark UI, then use its I/O and task count to narrow the cause to spill, skew, high I/O, or low parallelism.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/long-spark-stage](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/long-spark-stage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When one job dominates a workload's runtime, the time is usually concentrated in one or a few of that job's stages. Finding the longest stage, and reading its I/O and task count, narrows the problem down to a specific cause such as spill, skew, high I/O, or too little parallelism.

Use this page after the [jobs timeline](<jobs_timeline.md>) shows one or a few long jobs, or after you sort jobs by duration and open the longest one. If the timeline shows a different pattern, see the page for that pattern:

- [Failing jobs or executors removed](<failing_spark_jobs.md>)
- [Gaps between Spark jobs](<spark_job_gaps.md>)
- [Many small Spark jobs](<small_spark_jobs.md>)

## Find the longest stage

Start by identifying the longest stage of the job. Scroll to the list of stages at the bottom of the job page and order them by duration:

![Long Stage](<../_media/long_stage_19d8aa_c05c33.png>)

## Stage I/O details

Review high-level I/O data for this stage using the **Input**, **Output**, **Shuffle Read**, and **Shuffle Write** columns:

![Long Stage I/O](<../_media/long_stage_io_2c2cc9_45d89a.jpeg>)

Each column shows:

- **Input:** How much data this stage read from storage, such as Delta Lake, Parquet, or CSV files.
- **Output:** How much data this stage wrote to storage, such as Delta Lake, Parquet, or CSV files.
- **Shuffle Read:** How much shuffle data this stage read.
- **Shuffle Write:** How much shuffle data this stage wrote.

Record these numbers for later steps.

## Number of tasks

The number of tasks in the long stage can help identify the cause. The following screenshot shows where to find the number of tasks:

![Determining number of tasks](<../_media/long_stage_tasks_7bcbc1_b9a0eb.jpeg>)

A single task means the stage runs with no parallelism, so only one core does the work while the rest of the cluster waits. If the stage has one task, see [Long Spark stage with one task](<one_spark_task.md>).

## View more stage details

If the stage has more than one task, investigate further. Click the link in the stage's description to view details about the longest stage:

![Open Stage Info](<../_media/long_stage_description_ca89a4_075b57.png>)

Next, see [Skew and spill](<long_spark_stage_page.md>).
