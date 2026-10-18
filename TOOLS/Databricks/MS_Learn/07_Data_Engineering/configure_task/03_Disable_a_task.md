---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/configure_task/03_Disable_a_task"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-task"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure and edit tasks in Lakeflow Jobs - Disable a task

[← Types of tasks](<02_Types_of_tasks.md>) · [Advanced task settings →](<04_Advanced_task_settings.md>) · section 3/4 of [Configure and edit tasks in Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Create, configure, and edit tasks in a Lakeflow Job in the workspace UI, including task types, retries, and run-duration thresholds.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-task](https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-task); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Disable a task to skip it at run time without removing it from the job. The task keeps its configuration and run history, so you can re-enable it later without rebuilding the task.

Common scenarios for disabling a task include the following:

- Temporarily excluding a task while debugging an upstream issue without losing the task's settings.
- Pausing a broken task so the rest of the job continues to run on schedule.
- Keeping the job's Directed Acyclic Graph (DAG) and run history intact while deciding whether to remove a task.

To disable a task in a job:

1. Open the job and select the task in the DAG.
2. Click ![Circle off large icon.](<../../_media/circleofflargeicon_2a5443_38f5d5.svg>) to disable the task.

To re-enable a disabled task, select the task and click ![Check circle icon.](<../../_media/checkcircleicon_58ba2d_76deca.svg>).

To skip a task for a single run without changing the job settings, use [Run a job with different settings](<../run_now.md#with-different-params>) instead.

For how disabled tasks affect downstream tasks, repairs, and partial runs, see [Disabled tasks in Lakeflow Jobs](<../disabled_tasks.md>).

## Delete a task

To delete a task, do the following:

1. Select the task in the task graph.
2. Click ![Trash](<../../_media/trash_icon_0e2a4a_62d2d7.png>) and select **Delete task**.

To keep the task's configuration and run history instead of deleting it, [disable the task](#disable-task).

## Copy a task path

Certain task types, for example, notebook tasks, allow you to copy the path to the task source code:

1. Click the **Tasks** tab.
2. Select the task containing the path to copy.
3. Click ![Jobs Copy Icon](<../../_media/copy_icon_292c09_d233c0.png>) next to the task path to copy the path to the clipboard.
