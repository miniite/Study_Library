---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/run_job"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/run-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run Job task for jobs

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/run-job)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure a Run Job task in a Lakeflow Job to trigger other jobs in your Azure Databricks workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/run-job](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/run-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the **Run Job** task to trigger other jobs configured in your Azure Databricks workspace.

Important

Databricks does not support jobs with circular dependencies or that nest more than three `Run Job` tasks. Databricks might block deploying jobs with this pattern in a future release.

Circular dependencies are `Run Job` tasks that directly or indirectly trigger each other. For example:

- Job A triggers Job B.
- Job B triggers Job A.

## Configure a Run Job task

Add a `Run Job` task from the **Tasks** tab in the Jobs UI by doing the following:

1. Click ![Plus icon.](<../_media/plusicon_83f045_936c65.svg>) **Add task**.
2. Enter a name into the **Task name** field.
3. In the **Type** drop-down menu, select `Run Job`.
4. In the **Job** drop-down menu, select a job to be run by the task. To search for the job to run, start typing the job name in the **Job** menu.
5. (Optional) Configure **Job parameters** to be passed to the specified job.

   Job parameters are pushed down. Similar to **Run now with different parameters**, you can override the default parameters for the specified job.
6. (Optional) To configure retries, run-duration or streaming-backlog thresholds, or notifications, see  [Advanced task settings](<configure_task/_index.md>).
7. Click **Save task**.

To edit, clone, disable, or delete this task, see [Configure and edit tasks in Lakeflow Jobs](<configure_task/_index.md>).

## Additional resources

- [Run job task](<../23_Developers/job_task_types.md#run-job-task>): Define a `Run Job` task as code with Declarative Automation Bundles.
- [Configure and edit tasks in Lakeflow Jobs](<configure_task/_index.md>): Configure and edit tasks in Lakeflow Jobs.
