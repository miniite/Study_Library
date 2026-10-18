---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor/04_View_job_run_details"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor Lakeflow Jobs - View job run details

[← View runs for a single job](<03_View_runs_for_a_single_job.md>) · [How Azure Databricks determines job run status →](<05_How_Azure_Databricks_determines_jo.md>) · section 4/7 of [Monitor Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Monitor Lakeflow Jobs in the Azure Databricks UI: view jobs and runs, inspect run details and run status, view task run history, and export run results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor](https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The job run details page contains job output and links to logs, including information about the success or failure of each task in the job run. You can access job run details from the **Runs** tab for the job.

To view job run details from the **Runs** tab, click the link for the run in the **Start time** column in the runs list view. To return to the **Runs** tab for the job, click the **Job ID** value.

The **Job run details** page has **Graph**, **Timeline**, and **List** views for single-task and multi-task jobs. For serverless jobs, the job run sidebar also shows query metrics and performance insights across task runs. See [View query performance metrics for serverless jobs](<../diagnose_job_performance/_index.md>).

### Graph view

Click a task node in the graph to view task run details, including:

- Task details including run as, how the job was launched, start time, end time, duration, and status.
- The source code.
- The cluster that ran the task and links to its query history and logs.
- Metrics for the task.

![Jobs graph view.](<../../_media/jobs_graph_view_23b3a5_4e52f9.png>)

### Timeline view

Jobs have a timeline view to identify tasks that are taking a long time to complete, understand dependencies and overlap to help debug and optimize these jobs.

![Jobs timeline view.](<../../_media/jobs_timeline_view_d9dd4b_63d34b.png>)

For serverless jobs, queries and [query profiles](<../../09_Data_warehousing/query_profile/_index.md>) are integrated into the timeline view. Click the arrow next to a task name to view the query statements and their durations. Tasks and queries with performance insights show a lightbulb. Click a query statement to inspect its insights or open its query profile. See [View query performance metrics for serverless jobs](<../diagnose_job_performance/_index.md>).

### List view

By default, the list view shows the status, name, type, resource, duration, and dependencies. You can add and remove columns in this view.

You can search for a task by name, filter by task status or task type, and sort tasks by status, name, or duration.

For serverless jobs, a lightbulb in the **Insights** column marks tasks with query performance insights.

Click the **Job ID** value to return to the **Runs** tab for the job.

![Jobs list view.](<../../_media/jobs_list_view_61efb6_360326.png>)

To see where time is spent in a run and what you can do to reduce it, view the phase breakdown. See [View the run breakdown by phase](<../diagnose_job_performance/_index.md>).
