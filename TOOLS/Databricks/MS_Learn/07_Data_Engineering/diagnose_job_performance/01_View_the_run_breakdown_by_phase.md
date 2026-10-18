---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/diagnose_job_performance/01_View_the_run_breakdown_by_phase"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/diagnose-job-performance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose Lakeflow Jobs performance - View the run breakdown by phase

[← overview](<_index.md>) · [View metrics for streaming tasks →](<02_View_metrics_for_streaming_tasks.md>) · section 1/3 of [Diagnose Lakeflow Jobs performance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Diagnose and reduce Lakeflow Jobs run time using the run breakdown, streaming task metrics, and serverless query performance metrics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/diagnose-job-performance](https://learn.microsoft.com/en-us/azure/databricks/jobs/diagnose-job-performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The run breakdown shows where a job or task run spends time. When you view job run details, hover over the run's **Duration** to see the total duration broken down into the following phases:

- **Queued**
- **Waiting for resources**
- **Library installation**
- **Running**

![Run breakdown for a job run.](<../../_media/jobs_run_breakdown_ea2fca_57644b.png>)

The run breakdown is available for both job runs and task runs. For a job with multiple tasks, the job-level breakdown counts **Waiting for resources** only until the first task starts running. For the full breakdown of each task, view the run breakdown in the task run output.

Use the breakdown to identify which phase takes the most time, then use the following sections to understand the possible causes and what you can do to reduce that time.

Note

*Pipeline* tasks have different phases than most tasks. They are: created, waiting for resources, initializing, setting up tables, and running. For guidance on reducing high initialization and table setup times, see [Fix high initialization times in pipelines](<../fix_high_init.md>).

### Queued phase

Your job or task is waiting to start because of concurrency limits.

**Possible causes:**

- The job reached its maximum concurrent runs limit because a previous run of the same job is still in progress.
- Other jobs running at the same time reached the workspace-level concurrent run limit.

**What you can do:**

- Increase the [maximum concurrent runs setting](<../configure_job/_index.md>) for the job.
- Review your job schedules to reduce overlap. If jobs consistently compete for resources, consider staggering their start times. For more information, see the [Azure Databricks resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits).

### Waiting for resources phase

Your job or task is waiting for compute to become available before it can start running. What you can do to reduce the amount of wait time depends on your compute type.

| Compute type | Possible causes | What you can do |
| --- | --- | --- |
| Serverless | The [serverless job](<../run_serverless_jobs/_index.md>) uses standard performance mode, which has a startup latency of 4 to 6 minutes, depending on compute availability and whether you use Spark. | Switch to [performance-optimized mode](<../run_serverless_jobs/_index.md>) to reduce startup time. |
| Classic | - Slow VM launch time. - Quota exceeded or insufficient capacity delaying cluster launch. | - To optimize startup times without managing cluster or compute configuration, consider [migrating your job to serverless](<../../18_Compute/migration/_index.md>). - If you experience slow VM launch times, configure [instance pools](<../../18_Compute/pools.md>) with idle instance auto-termination to span the gap between your scheduled jobs. See also [pool best practices](<../../18_Compute/pool_best_practices.md>). - Group successive jobs as tasks within a single [multi-task job](<../compute.md>). Tasks within a job share the same cluster for the duration of the run, which avoids repeated cluster startup. This can provide significant speedups compared to successive job runs or third-party orchestrators, which cannot reuse clusters between job tasks. - To handle quota and capacity issues, enable [flexible node types](<../../18_Compute/flexible_node_types/_index.md>) so that Azure Databricks automatically falls back to compatible instance types when your preferred type is unavailable. If you consistently hit quota limits, you can also request a quota increase from your cloud provider. |

### Library installation phase

Your job is spending time installing libraries before it begins running.

| Compute type | Possible causes | What you can do |
| --- | --- | --- |
| Serverless | - Azure Databricks has not yet cached the environment and must create it. - The job installs many packages. - A custom PyPI repository might be slow to respond, especially when many tasks install packages in parallel. | - Reduce the number of packages needed. - Consider using a workspace base environment. |
| Classic | Library installation time is high because of the size and complexity of the environment defined on the cluster, especially when you use init scripts to install libraries at cluster startup. | Verify that the job uses only the packages needed for the run. |

### Running phase

A run can take longer than expected for many reasons. The following list is not exhaustive, but it covers some common causes and possible actions.

**Possible causes:**

- Data volume increased, so a longer runtime might be expected.
- Job or compute configuration changed.
- Code changes introduced slower queries or inefficient operations.

**What you can do:**

- Review recent changes using [Azure Databricks system tables](<../../25_Administration/system_tables/_index.md>), such as the [jobs system tables](<../../25_Administration/jobs/_index.md>) and [compute system tables](<../../25_Administration/compute/_index.md>).
- For serverless jobs, use query history to find which queries took the longest, and open their [query profile](<../../09_Data_warehousing/query_profile/_index.md>) to identify optimization opportunities. To find the relevant queries, open the job's [Timeline view](<../monitor/04_View_job_run_details.md#timeline-view>) by clicking **Timeline** or **Switch to timeline**, which integrates with query profiles, or use the **Query history** link in the **Compute** section of each task.
- For jobs running on classic compute, use the [Spark UI](<../../18_Compute/spark_ui_guide.md>) to diagnose slow stages and tasks. Start with the event timeline to spot long-running jobs, idle gaps, or failures, then drill into individual stages and tasks for details.

For serverless jobs, you can get additional [streaming task metrics](#streaming-observability) (Public Preview) and [query performance metrics](#query-performance-metrics).
