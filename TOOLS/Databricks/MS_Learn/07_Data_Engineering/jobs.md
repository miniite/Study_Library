---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/jobs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakeflow Jobs

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/)

<!-- explainer:start -->
> **From Microsoft Learn** - Lakeflow Jobs orchestrates data processing, machine learning, and analytics workflows on Azure Databricks, with scheduling, triggers, and control flow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/](https://learn.microsoft.com/en-us/azure/databricks/jobs/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakeflow Jobs is workflow automation for Azure Databricks, providing orchestration for data processing workloads so that you can coordinate and run multiple tasks as part of a larger workflow. You can optimize and schedule the execution of frequent, repeatable tasks and manage complex workflows.

## What are jobs?

In Databricks, a job is used to schedule and orchestrate tasks on Databricks in a workflow. Common data processing workflows include ETL workflows, running notebooks, and machine learning (ML) workflows, as well as integrating with external systems like dbt and Azure Data Factory (ADF).

Jobs consist of one or more tasks, and support custom control flow logic like branching (if / else statements) or looping (for each statements) using a visual authoring UI. Tasks can load or transform data in an ETL workflow, or build, train and deploy ML models in a controlled and repeatable way as part of your machine learning pipelines.

### Example: Daily data processing and validation job

The example below shows a job in Azure Databricks.

![An example showing a job in the UI with 4 tasks and a trigger to run daily.](<../_media/example_job_overview_436192_bbc49e.png>)

This example job has the following characteristics:

1. The first task ingests revenue data.
2. The second task is an if / else check for nulls.
3. If not, then a transformation task is run.
4. Otherwise, it runs a notebook task with a data quality validation.
5. It is scheduled to run at the same time every day.

To get a quick introduction to creating your own job, see [Create your first workflow with Lakeflow Jobs](<jobs_quickstart.md>).

## Orchestration concepts

There are three main concepts when using Lakeflow Jobs for orchestration in Azure Databricks: jobs, tasks, and triggers.

**Job** - A job is the primary resource for coordinating, scheduling, and running your operations. Jobs can vary in complexity from a single task running a Azure Databricks notebook to hundreds of tasks with conditional logic and dependencies. The tasks in a job are visually represented by a Directed Acyclic Graph (DAG). You can specify properties for the job, including:

- Trigger - this defines when to run the job.
- Parameters - run-time parameters that are automatically pushed to tasks within the job.
- Notifications - emails or webhooks to be sent when a job fails or takes too long.
- Git - source control settings for the job tasks.

**Task** - A task is a specific unit of work within a job. Each task can perform a variety of operations, including:

- A notebook task runs a Databricks notebook. You specify the path to the notebook and any parameters that it requires.
- A pipeline task runs a pipeline. You can specify existing Lakeflow pipelines, such as a materialized view or streaming table.
- A Python script task runs a Python file. You provide the path to the file and any necessary parameters.

There are many types of tasks. For a complete list, see [Types of tasks](<configure_task/_index.md>). Tasks can have dependencies on other tasks, and conditionally run other tasks, allowing you to create complex workflows with conditional logic and dependencies.

**Trigger** - A trigger is a mechanism that initiates running a job based on specific conditions or events. A trigger can be time-based, such as running a job at a scheduled time (for example, every day at 2 AM), or event-based, such as running a job when new data arrives in cloud storage.

## Monitoring and observability

Jobs provide built-in support for monitoring and observability. The following topics give an overview of this support. For more details about monitoring jobs and orchestration, see [Monitor Lakeflow Jobs](<monitor/_index.md>).

**Job monitoring and observability in the UI** - In the Azure Databricks UI you can view jobs, including details such as the job owner and the result of the last run, and filter by job properties. You can view a history of job runs, and get detailed information about each task in the job.

**Job run status and metrics** - Databricks reports job run success, and logs and metrics for each task within a job run to diagnose issues and understand performance.

**Notifications and alerts** - You can set up notifications for job events via email, Slack, custom webhooks and a host of other options.

**Custom queries through system tables** - Azure Databricks provides system tables that record job runs and tasks across the account. You can use these tables to query and analyze job performance and costs. You can create dashboards to visualize job metrics and trends, to help monitor the health and performance of your workflows.

## Limitations

The following limitations exist:

- A workspace is limited to 2000 concurrent task runs. A `429 Too Many Requests` response is returned when you request a run that cannot start immediately.
- The number of jobs a workspace can create in an hour is limited to 10000 (includes “runs submit”). This limit also affects jobs created by the REST API and notebook workflows.
- A workspace can contain up to 12000 saved jobs.
- A job can contain up to 1000 tasks.
- When tasks use dynamic values in their parameters, job parameters are limited to 10,000 characters.

## Manage workflows programmatically

Databricks has tools and APIs that allow you to schedule and orchestrate your workflows programmatically, including the following:

- [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/)
- [Declarative Automation Bundles](<../23_Developers/bundles_ac2b9f.md>)
- [Databricks extension for Visual Studio Code](<../23_Developers/vscode_ext.md>)
- [Databricks SDKs](<../23_Developers/sdks.md>)
- [Jobs REST API](https://docs.databricks.com/api/workspace/jobs)

For examples of using tools and APIs to create and manage jobs, see [Automate job creation and management](<automate/_index.md>). For documentation on all available developer tools, see [Developer tools use cases](<../23_Developers/dev_tools.md>).

External tools use the Databricks tools and APIs to programmatically schedule workflows. You can schedule your jobs using tools such as Azure Data Factory or Apache AirFlow.

### Workflow orchestration with Apache Airflow

You can use [Apache Airflow](https://airflow.apache.org/) to manage and schedule your data workflows. With Airflow, you define your workflow in a Python file, and Airflow manages scheduling and running the workflow. See [Orchestrate Lakeflow Jobs with Apache Airflow](<use_airflow_with_jobs/_index.md>).

### Workflow orchestration with Azure Data Factory

[Azure Data Factory (ADF)](https://learn.microsoft.com/en-us/azure/data-factory/) is a cloud data integration service that lets you compose data storage, movement, and processing services into automated data pipelines. You can use ADF to orchestrate an Azure Databricks job as part of an ADF pipeline.

ADF also has built-in support to run Databricks notebooks, Python scripts, or code packaged in JARs in an ADF pipeline.

To learn how to run a Databricks notebook in an ADF pipeline, see [Run a Databricks notebook with the Databricks notebook activity in Azure Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-databricks-notebook), followed by [Transform data by running a Databricks notebook](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-notebook).

To learn how to run a Python script in an ADF pipeline, see [Transform data by running a Python activity in Azure Databricks](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-python).

To learn how to run code packaged in a JAR in an ADF pipeline, see [Transform data by running a JAR activity in Azure Databricks](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-jar).
