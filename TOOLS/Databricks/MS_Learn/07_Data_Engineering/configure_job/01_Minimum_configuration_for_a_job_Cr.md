---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/configure_job/01_Minimum_configuration_for_a_job_Cr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure and edit Lakeflow Jobs - Minimum configuration for a job + Create a new job

[← overview](<_index.md>) · [Add tags to a job →](<02_Add_tags_to_a_job.md>) · section 1/5 of [Configure and edit Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Create, configure, and edit Lakeflow Jobs in the workspace UI: set schedules and triggers, control flow, parameters, tags, compute, and concurrency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job](https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Minimum configuration for a job

All jobs on Azure Databricks require the following:

- A task that contains logic to be run, such as a Databricks notebook. See [Configure and edit tasks in Lakeflow Jobs](<../configure_task/_index.md>)
- A compute resource to run the logic. The compute resource can be serverless compute, classic jobs compute, or all-purpose compute. See [Configure compute for jobs](<../compute.md>).
- A specified schedule for when the job should be run. Optionally, you can omit setting a schedule and trigger the job manually.
- A unique name.

This section describes the steps to create a new job with a notebook task and schedule with the workspace UI.

Jobs contain one or more tasks. You create a new job by configuring the first task for that job.

Note

Each task type has dynamic configuration options in the workspace UI. See [Configure and edit tasks in Lakeflow Jobs](<../configure_task/_index.md>).

1. In your workspace, click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** in the sidebar.
2. Click **Create**, then **Job**.
3. Click the **Notebook** tile to configure the first task. If the **Notebook** tile is not available, click **Add another task type** and search for **Notebook**.
4. Enter a **Task name**.
5. Select a notebook for the **Path** field.
6. Click **Save task**.

If your workspace is not enabled for serverless compute for jobs, you must select a **Compute** option. Databricks recommends always using jobs compute when configuring tasks.

A new job appears in the workspace jobs list with the default name `New Job <date> <time>`.

You can continue to add more tasks within the same job, if needed for your workflow. Jobs with greater than 100 tasks may have special requirements. For more information, see [Jobs with a large number of tasks](<../large_jobs.md>).

## Schedule a job

You can decide when your job is run. By default, it only runs when you [manually start it](<../run_now.md>), but you can also configure it to run automatically. You can create a [trigger](<../triggers.md>) to run a job on a schedule, or based on an event.

## Control the flow of tasks within the job

When configuring multiple tasks in jobs, you can use specialized tasks to control how the tasks run. See [Control the flow of tasks within Lakeflow Jobs](<../control_flow.md>).

## Select a job to edit in the workspace

To edit an existing job with the workspace UI, do the following:

1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
2. Optionally, select the **Jobs** and **Owned by me** filters.
3. Click your job's **Name** link.

Use the jobs UI to do the following:

- Edit job settings
- Rename, clone, or delete a job
- Add new tasks to an existing job
- Edit task settings

Note

You can also view the JSON definitions for use with REST API [get](https://docs.databricks.com/api/workspace/jobs/get), [create](https://docs.databricks.com/api/workspace/jobs/create), and [reset](https://docs.databricks.com/api/workspace/jobs/reset) endpoints.

## Edit job settings

The side pane contains the **Job details**. You can change the job schedule or trigger, job parameters, compute configuration, tags, [notifications](<../notifications.md>), the maximum number of concurrent runs, duration thresholds, and Git settings. You can also edit job permissions if [job access control](<../privileges_e21d18/_index.md>) is enabled.

## Add parameters for all job tasks

Parameters configured at the job level are passed to the job's tasks that accept key-value parameters, including Python wheel files configured to accept keyword arguments. See [Parameterize jobs](<../parameters_60d125.md>).
