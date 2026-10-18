---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/configure_task"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-task"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure and edit tasks in Lakeflow Jobs

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-task)

<!-- explainer:start -->
> **From Microsoft Learn** - Create, configure, and edit tasks in a Lakeflow Job in the workspace UI, including task types, retries, and run-duration thresholds.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-task](https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-task); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create, configure, and edit tasks in a Lakeflow Job using the **Jobs & Pipelines** workspace UI.

Azure Databricks manages tasks as components of Lakeflow Jobs. A job has one or more tasks. You create a new job in the workspace UI by configuring the first task. To configure a new job, see [Configure and edit Lakeflow Jobs](<../configure_job/_index.md>).

Each task has an associated compute resource that runs the task logic. If you are using serverless, Azure Databricks configures your compute resources. If you are not using serverless, see [Configure compute for jobs](<../compute.md>).

Azure Databricks has other entry points and tools for task configuration, including the following:

- [Jobs REST API reference](https://docs.databricks.com/api/workspace/jobs)
- [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/)
- [Create and manage scheduled notebook jobs](<../../20_Notebooks/schedule_notebook_jobs.md>)

## Sections (read in order)

1. [Create or configure a task](<01_Create_or_configure_a_task.md>)
2. [Types of tasks](<02_Types_of_tasks.md>)
3. [Disable a task](<03_Disable_a_task.md>)
4. [Advanced task settings](<04_Advanced_task_settings.md>)
