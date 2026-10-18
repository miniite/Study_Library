---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/diagnose_job_performance/03_View_query_performance_metrics_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/diagnose-job-performance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose Lakeflow Jobs performance - View query performance metrics for serverless jobs

[← View metrics for streaming tasks](<02_View_metrics_for_streaming_tasks.md>) · [overview ↑](<_index.md>) · section 3/3 of [Diagnose Lakeflow Jobs performance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Diagnose and reduce Lakeflow Jobs run time using the run breakdown, streaming task metrics, and serverless query performance metrics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/diagnose-job-performance](https://learn.microsoft.com/en-us/azure/databricks/jobs/diagnose-job-performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you run a serverless job, Azure Databricks surfaces selected [Query Profile](<../../09_Data_warehousing/query_profile/_index.md>) metrics and [performance insights](<../../09_Data_warehousing/performance_insights/_index.md>) directly in the job run UI, so you can identify performance issues without opening a separate query profile for each query. Use these metrics to investigate why a run is slow, or to compare performance between two runs.

Azure Databricks displays the following query metrics and performance insights for a serverless job run:

- **Rows read** and **rows written** per task run and aggregated across tasks for the job run.
- **Total number of queries** per task run and aggregated across tasks for the job run.
- A **performance insights indicator** (lightbulb) on a task when one or more queries in that task have performance insights.
- **Performance insights** in the job run sidebar that aggregate insights across tasks, suggest next steps, and link to affected queries.

These metrics and insights appear in different places depending on how you're viewing the run:

| Where it appears | What you see |
| --- | --- |
| Job run sidebar | Rows read and written, total query count, and performance insights across task runs. |
| Task run sidebar | Rows read and written, total query count, and an insights indicator for the task run. |
| Graph view | A lightbulb badge on a task node when any of the task's queries have performance insights. |
| Timeline view | A lightbulb next to the task name with a count of queries with insights, plus a lightbulb on each query that has insights. |
| List view | A lightbulb in the **Insights** column when any of the task's queries have performance insights. If you don't see this column, add it from the column picker. |

**Click and hover behavior:**

- In the **Timeline view**, hover over a task to see its aggregated metrics and any performance insights for the task's queries.
- In the **Graph view** or **List view**, click the lightbulb on a task to open the **Timeline view** with that task's queries expanded.
- In the **Timeline view**, click the **query text** of a query that has a lightbulb to open a pane with an overview of the performance insights for that query.

To investigate why a serverless job runs slower than expected:

1. Open the job run.
2. Switch to the **Timeline view**.
3. Identify tasks taking longer than expected based on the duration distribution.
4. Hover over a long-running task to see:
   - **Rows read** and **rows written**: check whether the task processed more data than usual.
   - **Total number of queries**: spot changes in workload shape.
   - The **performance insights indicator**: spot regressions or inefficient code changes.
5. If higher data volume explains the increased duration, the slowdown might be expected. Otherwise, expand the task in the timeline to see its individual queries. Queries with detected insights show a lightbulb next to them.
6. Click the **query text** of a query with a lightbulb to open a pane with the performance insights for that query.
7. Apply the recommended changes and re-run the job to confirm the issue is resolved.

If **Optimize** appears in the task run's **Query metrics** section, select it to open Genie Code with the job's insights. Review any proposed changes before accepting them. See [Optimize with Genie Code](<../../09_Data_warehousing/performance_insights/_index.md>).

For the full list of insights and what they mean, see [Query performance insights](<../../09_Data_warehousing/performance_insights/_index.md>). For deeper query execution details, see [Query profile](<../../09_Data_warehousing/query_profile/_index.md>).

Tip

These same metrics make it simple to spot differences between a slow run and a previous fast run. Open both runs side by side and compare:

- **Rows read** and **rows written** to identify changes in data volume.
- **Total number of queries** to identify changes in workload shape.
- **Performance insights** to identify inefficiencies introduced since the previous run.

### Query performance metrics limitations

- These metrics and insights apply to **serverless** Lakeflow Jobs only. Job runs on classic compute don't show this information.
- Task run query metrics include the first 100 queries in each task run. If a task run has more queries, its metrics reflect only the first 100.
- Job run query metrics combine metrics from up to 50 task runs, using the first 100 queries in each task run.
