---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/pipeline/02_Run_a_pipeline_continuously_with_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/pipeline"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline task for jobs - Run a pipeline continuously with a continuous job

[← Configure a pipeline task with the Jobs UI](<01_Configure_a_pipeline_task_with_the.md>) · [Schedule a pipeline with the pipeline UI →](<03_Schedule_a_pipeline_with_the_pipel.md>) · section 2/3 of [Pipeline task for jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Configure a pipeline task in a Lakeflow Job to run a pipeline as part of a workflow, on a schedule, or continuously with a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/pipeline](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/pipeline); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a [continuous job](<../continuous.md>) contains a pipeline task, the job runs the pipeline continuously. You don't need to set the pipeline's built-in **Pipeline mode** to continuous: the job's schedule determines the execution mode and takes precedence over the **Pipeline mode** setting.

This applies only to Lakeflow pipelines. Standalone materialized views and streaming tables always run in triggered mode.

A continuous pipeline wrapped in a continuous job can use serverless [performance modes](<../serverless.md#performance>), such as Standard mode, which the pipeline's built-in continuous mode doesn't support.

Databricks recommends running continuous pipelines with a continuous job rather than the pipeline's built-in continuous setting. To avoid unexpected behavior, set the pipeline's **Pipeline mode** to triggered (the default) when you wrap it in a continuous job. For more information, see [Run a continuous pipeline with a continuous job](<../pipeline_mode.md#continuous-with-jobs>).

You can create the continuous job in the Jobs UI, directly from the pipeline page, or with Declarative Automation Bundles. See [Schedule a pipeline with the pipeline UI](#pipeline-schedule) and [Define a continuous pipeline job in Declarative Automation Bundles](#dabs-continuous-pipeline).

### Define a continuous pipeline job in Declarative Automation Bundles

The following Declarative Automation Bundles example defines a continuous job that runs a pipeline as a task. Setting `continuous.pause_status` to `UNPAUSED` runs the pipeline continuously, and `performance_target: STANDARD` runs the job in Standard performance mode.

```yaml
# resources/continuous_job.yml
resources:
  jobs:
    continuous_pipeline_job:
      name: continuous_pipeline_job
      performance_target: STANDARD
      continuous:
        pause_status: UNPAUSED
      email_notifications:
        on_failure:
          - your_email@example.com
      tasks:
        - task_key: refresh_pipeline
          pipeline_task:
            pipeline_id: ${resources.pipelines.example_pipeline.id}
```

To migrate an existing continuous pipeline to a continuous job, remove the `continuous` field from the pipeline definition. The job then configures continuous execution.

For the equivalent Jobs API payload, see the [`jobs/create`](https://docs.databricks.com/api/workspace/jobs/create) reference.

## Database Table Sync pipeline

The **Database Table Sync pipeline** task is a pipeline task that runs the pipeline maintaining a [Lakebase synced table](<../../08_Lakebase_Postgres/sync_tables/_index.md>). Use it to refresh a synced table on a schedule, or when the source Unity Catalog table changes, so that operational applications read current data from Lakebase Postgres.

In the task **Type** drop-down, **Database Table Sync pipeline** appears under **Ingestion and Transformation**. Selecting it configures a pipeline task. In the **Pipeline** field, choose the pipeline associated with the synced table you want to refresh.

To configure the task for your synced table, see [Database Table Sync pipeline task](<../../08_Lakebase_Postgres/sync_tables/03_Schedule_or_trigger_subsequent_syn.md#database-table-sync-pipeline-task>).

## Ingestion pipeline

The **Ingestion pipeline** task is a pipeline task that runs an ingestion pipeline. In the task **Type** drop-down, choosing **Ingestion pipeline** starts the **Add data** wizard, which creates a pipeline task for an ingestion pipeline.

The wizard's first page asks for the data source. The following pages depend on the source you select. For example, if you select MySQL, see [Option 1: Azure Databricks UI](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/mysql-pipeline#using-databricks-ui) for the steps. For the available sources, see [Lakeflow Connect connector concepts](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/).

## Parameters

You can access [job](<../job_parameters.md>) or [task](<../task_parameters.md>) parameters in your pipeline task using dynamic value references. You can override parameters by adding **Key**-**Value** pairs in the **Parameters** of your task configuration.

For details on how to access the parameter values from within your pipeline, see [Access parameter values from a task](<../parameter_use.md>).

## Concurrency limits with pipeline tasks

A pipeline can only run one update at a time. Jobs that contain a pipeline task are subject to the following concurrency caps:

- A job with `max_concurrent_runs > 1` that contains a pipeline task is capped to a single concurrent run. The job UI shows a notice when this cap is applied.
- A pipeline task wrapped in a [for-each task](<../for_each.md>) is capped to one concurrent iteration, regardless of the loop's configured concurrency.

Plan around these caps when designing parameterized pipelines that you intend to run with many parameter combinations or in tight schedules.
