---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor/05_How_Azure_Databricks_determines_jo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor Lakeflow Jobs - How Azure Databricks determines job run status

[← View job run details](<04_View_job_run_details.md>) · [View and run a job created with Declarative Automation Bundles →](<06_View_and_run_a_job_created_with_De.md>) · section 5/7 of [Monitor Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Monitor Lakeflow Jobs in the Azure Databricks UI: view jobs and runs, inspect run details and run status, view task run history, and export run results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor](https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks determines whether a job run was successful based on the outcome of the job's *leaf tasks*. A leaf task is a task that has no downstream dependencies. A job run can have one of the following outcomes:

- Succeeded: All tasks were successful.
- Succeeded with failures: Some tasks failed, but all leaf tasks were successful.
- Failed: One or more leaf tasks failed.
- Skipped: The job run was skipped (for example, a task might be skipped because you exceeded the maximum concurrent runs for your job or your workspace).
- Timed Out: The job run took too long to complete and timed out.
- Canceled: The job run was canceled (for example, a user manually canceled the ongoing run).

Individual tasks can also terminate with a `Disabled` status when you explicitly disable them in the job settings, or when Lakeflow Jobs disables them for a run because an upstream task is disabled. Disabled tasks show a ![Circle off large icon.](<../../_media/circleofflargeicon_2a5443_38f5d5.svg>) in the upper right corner of the DAG. See [Disabled tasks in Lakeflow Jobs](<../disabled_tasks.md>).

## View job performance metrics

Streaming task metrics and serverless query performance metrics are documented with the other job performance tools. See [Diagnose Lakeflow Jobs performance](<../diagnose_job_performance/_index.md>).

## View task run history

To view the run history of a task, including successful and unsuccessful runs:

1. Click a task on the **Job run details** page. The **Task run details** page appears.
2. Select the task run in the run history drop-down menu.

## View task run history for a `For each` task

Accessing the run history of a `For each` task is the same as for a standard Lakeflow Jobs task. You can click the `For each` task node on the **Job run details** page or the corresponding cell in the matrix view. However, unlike a standard task, the run details for a `For each` task are presented as a table of the nested task's iterations.

To view only failed iterations, click **Only failed iterations**.

To view the output of an iteration, click the **Start time** or **End time** values of the iteration.

![Jobs For each task run history.](<../../_media/jobs_for_each_task_run_history_1df2c8_eb8f47.png>)

## View lineage information for a job

If Unity Catalog is enabled in your workspace, you can view [lineage information](<../../27_Unity_Catalog/data_lineage/_index.md>) for any Unity Catalog tables in your workflow. If lineage information is available for your workflow, you see a link with a count of upstream and downstream tables in the **Job details** pane for your job, the **Job run details** pane for a job run, or the **Task run details** pane for a task run. Click the link to show the list of tables. Click a table to see detailed information in [Catalog Explorer](<../../06_Data_guides/catalog_explorer.md>).
