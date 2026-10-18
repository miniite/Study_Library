---
id: "TOOLS/Databricks/MS_Learn/18_Compute/jobs_timeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/jobs-timeline"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Jobs timeline

**Learn page** · `troubleshooting` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/jobs-timeline)

<!-- explainer:start -->
> **From Microsoft Learn** - Start debugging Spark performance with the jobs timeline in the Spark UI to spot failing jobs, gaps between jobs, long jobs, or many small jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/jobs-timeline](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/jobs-timeline); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The jobs timeline in the Spark UI shows which jobs run, how long each job takes, and whether any jobs or executors fail. Start with the jobs timeline when a pipeline or query is slow or expensive. The pattern in the timeline determines which page in this guide to read next.

Use this page at the start of an investigation, before you know whether the problem is failures, idle time, one long job, or many short jobs. To open the Spark UI, see [How to open the Spark UI](<spark_ui_guide.md#how-to-open-the-spark-ui>).

## How to open the jobs timeline

In the Spark UI, click **Jobs**, and then click **Event Timeline**, as highlighted in red in the following screenshot. The example timeline shows when the driver and executor 0 are added:

![Jobs Timeline](<../_media/jobs_timeline_e921dd_3237e7.png>)

## What to look for

The following sections describe patterns in the event timeline that point to the cause of a performance or cost issue. Each section ends with a link to the page that diagnoses that pattern.

Note

A job appears as **running** from the moment it's submitted, not from when its first task starts. When you submit jobs in parallel, for example using multiple threads and `Futures`, all of the jobs can appear to start at the same time. This is expected and doesn't indicate a problem on its own.

### Failing jobs or failing executors

In the event timeline, failed jobs and removed executors have a red status, for example:

![Failing Jobs](<../_media/failing_jobs_beb1ff_b5cde0.png>)

If the timeline shows failed jobs or removed executors, see [Failing jobs or executors removed](<failing_spark_jobs.md>).

### Gaps in execution

Look for gaps of a minute or more, for example:

![Job Gaps](<../_media/job_gaps_34daa1_11ebbd.png>)

This example has several gaps, and red arrows highlight a few of them. Short gaps are expected while the driver coordinates work. Gaps of a minute or more need investigation when they occur in the middle of a pipeline. If the cluster runs continuously, a gap might be a pause between workloads. To tell the difference, compare the gaps with the times your workload started and ended.

If the timeline shows long, unexplained gaps in the middle of a pipeline, see [Gaps between Spark jobs](<spark_job_gaps.md>).

### Long jobs

Check whether one or a few long jobs dominate the timeline. In this example, one job takes much longer than the others, so it's the job to investigate:

![Long Jobs](<../_media/long_jobs_94476b_d1b0a1.png>)

To investigate a long job, click it, and then see [Diagnosing a long job in Spark](<long_spark_stage.md>).

### Many small jobs

Look for a timeline dominated by small jobs, for example:

![Small Jobs](<../_media/small_jobs_6fdae3_89e00c.png>)

Each thin blue line is a small job that takes a few seconds or less.

If the timeline shows mostly small jobs, see [Many small Spark jobs](<small_spark_jobs.md>).

### None of the above

If the timeline doesn't match any of the preceding patterns, find the longest job. Sort the jobs by duration, and then click the link in the description of the longest job:

![Identifying Longest Job](<../_media/find_long_job_09c7db_b102b4.png>)

After you open the page for the longest job, investigate its longest stage. See [Diagnosing a long job in Spark](<long_spark_stage.md>).
