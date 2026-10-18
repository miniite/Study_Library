---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/run_serverless_jobs/04_View_query_details_for_job_runs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run your Lakeflow Jobs with serverless compute for workflows - View query details for job runs

[← Select a performance mode](<03_Select_a_performance_mode.md>) · [overview ↑](<_index.md>) · section 4/4 of [Run your Lakeflow Jobs with serverless compute for workflows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Run Lakeflow Jobs on serverless compute for workflows: Azure Databricks manages and scales compute, with autoscaling and Photon enabled automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs](https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can view detailed runtime information for your Spark statements, such as metrics and query plans.

To access query details from the jobs UI, use the following steps:

1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
2. Optionally, select the **Jobs** filter.
3. Click the **Name** of the job you want to view.
4. Click the specific run you want to view.
5. Click **Timeline** to view the run as a timeline, split into individual tasks.
6. Click the arrow next to the task name to show query statements and their runtimes.

   ![A task with several query statements and their runtimes in timeline view from the jobs UI.](<../../_media/timeline_view_6c2a53_0f509b.png>)
7. Click a statement to navigate to its [query profile](<../../09_Data_warehousing/query_profile/_index.md>), which shows execution details and metrics for the query.

To view the query history for a task:

1. In the **Compute** section of the **Task run** side pane, click **Query history**.
2. You are redirected to the Query History, prefiltered based on the task run ID of the task you were in.

For information on using query history, see [Access query history for pipelines](<../query_history.md>) and [Query history](<../../09_Data_warehousing/query_history.md>).

## Limitations

For a list of serverless compute for workflows limitations, see [Serverless compute limitations](<../../18_Compute/limitations/_index.md>) in the serverless compute release notes.
