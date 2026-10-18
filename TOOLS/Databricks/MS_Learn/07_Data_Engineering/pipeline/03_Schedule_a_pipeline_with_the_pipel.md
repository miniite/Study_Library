---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/pipeline/03_Schedule_a_pipeline_with_the_pipel"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/pipeline"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline task for jobs - Schedule a pipeline with the pipeline UI

[← Run a pipeline continuously with a continuous job](<02_Run_a_pipeline_continuously_with_a.md>) · [overview ↑](<_index.md>) · section 3/3 of [Pipeline task for jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Configure a pipeline task in a Lakeflow Job to run a pipeline as part of a workflow, on a schedule, or continuously with a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/pipeline](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/pipeline); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Adding a schedule to a pipeline creates a job with a single pipeline task. For more advanced triggering options, see [Configure a pipeline task with the Jobs UI](#pipeline-task).

Configure a pipeline task in a scheduled job using the pipeline UI by completing the following steps:

1. In your workspace, click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** in the sidebar.
2. Click on the pipeline **Name**. The pipeline UI appears.
3. Click **Schedule**.
   - If no schedule exists for the pipeline, the **New schedule** dialog appears.
   - If one or more schedules already exist, click **Add schedule**.
4. In the **Trigger type** drop-down list, select a trigger type:
   - **Scheduled** creates a time-based schedule. Select **Advanced** for more options, including cron syntax.
   - **Continuous** creates a [continuous job](<../continuous.md>) that runs the pipeline continuously. See [Run a pipeline continuously with a continuous job](#continuous-pipeline).
5. Enter a unique name for the job in the **Job name** field.
6. (Optional) To run the pipeline in Standard performance mode, clear the **Performance optimized** checkbox. See [Select a performance mode](<../serverless.md#performance>).
7. (Optional) Under **More options**, configure one or more email addresses to receive alerts on pipeline start, success, or failure.
8. Click **Create**.

For a continuous schedule, Azure Databricks starts the run automatically. To stop it, click **Stop** on the pipeline page or pause the schedule. Both actions also cancel the active update.

Note

If the pipeline is included in one or more scheduled jobs, the **Schedule** button shows the number of existing schedules, for example, **Schedule (5)**.

## Add a schedule to a materialized view or streaming table in Databricks SQL

Materialized views and streaming tables defined in Databricks SQL support time-based scheduling specified in `CREATE` or `ALTER` commands.

For details, see the following articles:

- [CREATE MATERIALIZED VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-materialized-view)
- [CREATE STREAMING TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-streaming-table)
- [ALTER MATERIALIZED VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-materialized-view)
- [ALTER STREAMING TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-streaming-table)

## Additional resources

- [Pipeline task](<../../23_Developers/job_task_types.md#pipeline-task>): Define a pipeline task as code with Declarative Automation Bundles.
- [Triggered vs. continuous pipeline mode](<../pipeline_mode.md>): Learn about pipeline trigger modes.
- [Configure task parameters](<../task_parameters.md>): Pass parameters to the task.
