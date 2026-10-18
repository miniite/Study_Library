---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/clean_room_notebook"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/clean-room-notebook"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Clean Room notebook task for jobs

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/clean-room-notebook)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure a Clean Room notebook task in a Lakeflow Job to run a Azure Databricks notebook in a clean room as part of a workflow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/clean-room-notebook](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/clean-room-notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the Clean Room notebook task to run Databricks notebooks in a [Clean Room](<../10_Data_sharing/clean_rooms/_index.md>) as part of a workflow.

For more information about using Clean Room notebook tasks to create complex workflows, see [Use Lakeflow Jobs to run clean room notebooks](<../10_Data_sharing/clean_room_notebook/_index.md>).

For more information about Clean Rooms, including limitations, see [Limitations](<../10_Data_sharing/clean_rooms/05_Limitations.md#limitations>).

## Requirements

The principal who runs the task must have the `EXECUTE CLEAN ROOM TASK` privilege on the Clean Room that the notebook is in.

## Configure a Clean Room notebook task

You can add a task to an existing workflow or create a new job that uses the Clean Room notebook task type.

Note

The jobs UI displays options dynamically based on other configured settings.

1. Navigate to the task edit page and select the Clean Room notebook task type:

   For a new job:

   1. In your workspace, click ![Workflows icon.](<../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** in the sidebar.
   2. Under **New**, click **Job**.
   3. In the **Type** drop-down menu, select `Clean Room notebook`.

   For an existing job:

   1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
   2. Optionally, select the **Jobs** and **Owned by me** filters.
   3. Select the job and go to the **Tasks** tab.
   4. Click ![Plus icon.](<../_media/plusicon_83f045_936c65.svg>) **Add task** and select **Clean Room notebook**.
2. Select the **Clean Room** that contains the notebook.
3. Select the **Notebook**.
4. (Optional) If the notebook run depends on another task being completed, select the task dependencies from the **Depends on** drop-down menu.
5. (Optional) If the notebook uses `dbutils.widgets` to pass parameters, configure **Parameters** as key-value pairs that can be accessed by the notebook. See [Configure task parameters](<task_parameters.md>).
6. (Optional) To configure retries, run-duration or streaming-backlog thresholds, or notifications, see  [Advanced task settings](<configure_task/_index.md>).
7. Click **Save task**.
8. Review the notebook and confirm that the notebook content is up to date.

   The notebook is displayed in preview mode.
9. Click **Continue**.

To edit, clone, disable, or delete this task, see [Configure and edit tasks in Lakeflow Jobs](<configure_task/_index.md>).

## Additional resources

- [Clean room notebook task](<../23_Developers/job_task_types.md#clean-room-notebook-task>): Define a clean room notebook task as code with Declarative Automation Bundles.
- [What is Azure Databricks Clean Rooms?](<../10_Data_sharing/clean_rooms/_index.md>): Learn about clean rooms.
- [Configure task parameters](<task_parameters.md>): Pass parameters to the notebook.
