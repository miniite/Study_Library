---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor/02_View_recent_runs_across_all_jobs_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor Lakeflow Jobs - View recent runs across all jobs and pipelines

[← View jobs and pipelines](<01_View_jobs_and_pipelines.md>) · [View runs for a single job →](<03_View_runs_for_a_single_job.md>) · section 2/7 of [Monitor Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Monitor Lakeflow Jobs in the Azure Databricks UI: view jobs and runs, inspect run details and run status, view task run history, and export run results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor](https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can view a list of running and recently completed runs for all jobs and pipelines in a workspace that are accessible by you, including runs started by external orchestration tools such as Apache Airflow or Azure Data Factory. To view the list of recent runs:

1. Click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** in the sidebar.
2. Click the **Runs** tab to display the Finished runs count graph and the list of job and pipeline runs.
3. (Optional) Click **Jobs** or **Pipelines** to filter the list by type.



The runs list includes filtering options across the top, a [graph](#finished-runs-graph) of recently finished runs and top 5 errors, and a [list](#finished-runs-list) of recently completed runs.

You can filter by:

- **Name** of the job or pipeline.
- **All**, **Jobs**, or **Pipelines**.
- **Pipeline type** (ETL, Ingestion, MV/ST, or Database Table Sync).
- The **Run as** user.
- The run **Start or end time**. The selected time range is matched against each run's end time for completed runs, or its start time for in-progress runs.
- The **Run status**.
- **Run ID** to find a specific run.
- The **Error code** for failed runs.

Filters apply to the graph, the error codes, and the list of runs.

Note

Runs submitted through the Jobs API `runs/submit` endpoint, including runs from the Apache Airflow `DatabricksSubmitRunOperator`, are one-time runs that aren't backed by a saved job. Because these runs have no associated job, you can't find them by filtering on a job **Name**. Filter by **Run ID**, **Run as**, or **Start time** instead. To create durable jobs that appear in **Name** searches and support retries, create a job and then run it rather than using `runs/submit`.

### Finished runs count graph

The **Finished runs count** graph shows the number of runs completed in the last 48 hours. By default, the graph shows failed, skipped, and successful runs. You can also filter the graph to show specific run statuses or restrict the graph to a specific time range.

![Jobs finished runs count graph.](<../../_media/jobs_finished_runs_count_graph_e5f3b3_43c3a3.png>)

Note

The **Finished runs count** graph appears only when you filter to **Jobs** or **Pipelines**. It is not shown when **All** is selected. The graph is shown for admins for all runs. For non-admins, you must click **Run as** and select **me**.

The filters at the top of the **Runs** tab apply to the graph.

To limit the time range displayed in the **Finished runs count** graph, define a time range in the filter. Alternatively, you can click and drag your cursor in the graph to select the time range. The graph and the runs table update to show runs from only the defined time range.

The **Top 5 error types** table shows a list of the most frequent error types from the selected time range, allowing you to quickly see the most common causes of issues in your workspace.

### Runs list

The **Runs** tab also includes a table of job and pipeline runs from the last 60 days. Azure Databricks retains run history for 60 days for both jobs and pipelines. By default, the table includes details on failed, skipped, and successful runs.



The filters at the top of the **Runs** tab apply to the list.

By default, the list of runs in the runs table displays the following:

- The start time for the run.
- The name of the job or pipeline associated with the run.
- The type (**Job** or **Pipeline**) of the run.
- The username the run runs as.
- What triggered the run (**Launched**): a schedule, an API request, or a manual start.
- The time elapsed for a running job or pipeline or the total running time for a completed run. The UI displays a warning if the duration exceeds a configured [expected completion time](<../configure_job/_index.md>).
- The status of the run: **Queued**, **Pending**, **Running**, **Skipped**, **Succeeded**, **Succeeded with failures**, **Failed**, **Timed Out**, **Canceling**, or **Canceled**.
- Any error code that the run terminated with.
- Any parameters for the run.
- To stop a running job or pipeline, click the stop button. To open actions for the run, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) (for example, to stop an active run or delete a completed run).

To change the columns displayed in the runs list, click ![Columns icon.](<../../_media/columnsicon_ef68b3_b2b3a0.svg>) and select or clear columns.

To view [job run details](#job-run-details), click the link in the **Start time** column for the run. To view job or pipeline details, click the name in the **Job** column.
