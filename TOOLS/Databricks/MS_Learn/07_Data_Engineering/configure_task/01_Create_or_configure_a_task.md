---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/configure_task/01_Create_or_configure_a_task"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-task"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure and edit tasks in Lakeflow Jobs - Create or configure a task

[← overview](<_index.md>) · [Types of tasks →](<02_Types_of_tasks.md>) · section 1/4 of [Configure and edit tasks in Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Create, configure, and edit tasks in a Lakeflow Job in the workspace UI, including task types, retries, and run-duration thresholds.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-task](https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-task); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To edit an existing task or add a new task with the workspace UI, select an existing job using the following steps:

1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
2. Optionally, select the **Jobs** and **Owned by me** filters.
3. Click your job's **Name** link.
4. Click the **Tasks** tab. The task graph appears.
5. To edit a task, click the task name. The task configuration appears below the task graph.
6. To add a task:
   - If the job has no tasks yet, the task graph shows buttons for recent task types. Click the button for your task type, or click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add another task type** to choose a different type.
   - If the job already has one or more tasks, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add task** in the task graph.
