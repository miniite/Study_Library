---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/schedule_notebook_jobs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/schedule-notebook-jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage scheduled notebook jobs

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/schedule-notebook-jobs)

<!-- explainer:start -->
> **From Microsoft Learn** - Create, schedule, and manage Databricks notebook jobs directly from the notebook UI, including compute selection, parameters, and email notifications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/schedule-notebook-jobs](https://learn.microsoft.com/en-us/azure/databricks/notebooks/schedule-notebook-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create and manage notebook jobs directly in the notebook UI. If a notebook is already assigned to one or more jobs, you can create and manage schedules for those jobs. If a notebook is not assigned to a job, you can create a job and a schedule to run the notebook. To learn more about scheduling jobs, see [Run jobs on a schedule](<../07_Data_Engineering/scheduled.md>).

## Schedule a notebook job

Tip

Tell [Genie Code](<../11_Genie/genie_code.md>) to do this for you:

```
Schedule this notebook to run daily at 9am PST.
```

To schedule a notebook job to run periodically:

1. In the notebook, click **![Calendar icon.](<../_media/calendaricon_9f43c0_dc4457.svg>) Schedule** in the upper-right.

   If no jobs exist for this notebook, the **New schedule** dialog appears.

   ![Schedule notebook dialog](<../_media/schedule_dialog_c3c30a_9b4eea.png>)

   If jobs already exist for the notebook, the **Schedules** dialog shows the list of jobs. To add a new schedule, click **Add schedule**.

   ![Job list dialog](<../_media/job_list_dialog_150d1a_b2bd08.png>)
2. In the **New Schedule** dialog, optionally enter a name for the job. The default name is the name of the notebook.
3. Select **Simple** to run your job on a simple schedule, such as every day, or **Advanced** to define a custom schedule for running the job, such as a specific time every day. Use the drop-downs to specify the frequency. If you choose **Advanced**, you can also use cron syntax to specify the frequency.
4. In the **Compute** drop-down list, select the compute resource to run the task.

   If the notebook is attached to a SQL warehouse, the default compute is the same SQL warehouse.

   If your workspace is Unity Catalog-enabled and [Serverless Jobs](<../07_Data_Engineering/run_serverless_jobs/_index.md>) is enabled, the compute choice defaults to serverless compute.

   If you have the **Allow unrestricted cluster creation** entitlement, you can click **Add new job cluster** to configure and create a [new job cluster](<../07_Data_Engineering/compute.md>).

   You can also select an existing all-purpose compute resource.
5. If you use serverless, select the performance mode. See [Select a performance mode](<../07_Data_Engineering/run_serverless_jobs/_index.md>).
6. Optionally, under **More options**, you can specify email addresses to receive notifications on job events. See [Add notifications on a job](<../07_Data_Engineering/notifications.md>).
7. Optionally, under **More options**, enter any **Parameters** to pass to the job. Click **Add** and specify the key and value of each parameter. Parameters set the value of the [notebook widget](<widgets/_index.md>) specified by the key of the parameter. Use [dynamic value references](<../07_Data_Engineering/dynamic_value_references/_index.md>) to pass a limited set of dynamic values as part of a parameter value.
8. Click **Create**.

## Run a notebook job

To manually run a notebook job:

1. In the notebook, click **![Calendar icon.](<../_media/calendaricon_9f43c0_dc4457.svg>) Schedule** in the upper-right.
2. Click ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) next to the scheduled job, then click **Run now**.
3. To view the [job run details](<../07_Data_Engineering/monitor/_index.md>), click the job name.

## View last successful run and update notebook

There are several ways to view the last successful scheduled job run directly in the notebooks UI:

- Click **Schedule** in the upper-right. Hover over the schedule you're interested in, then click **![Calendar icon.](<../_media/calendaricon_9f43c0_dc4457.svg>) View last successful run**.
- Click **![Dashboard icon.](<../_media/dashboardicon_57dc7a_544caa.svg>) Notebook and dashboard views** in the upper-right, then click **![Calendar icon.](<../_media/calendaricon_9f43c0_dc4457.svg>) View last successful run** for either the notebook view or the dashboard view.
- Click **![History icon.](<../_media/historyicon_ea60e6_a426eb.svg>) Version history** in the right sidebar, then click **Last successful scheduled run**.

The notebook view of the last successful job run shows the latest run results in the cell outputs.

- To update the notebook to the latest run, click **Update notebook with run** at the top.
- To exit this view and switch back to the original notebook, click **Edit notebook**.

## Manage scheduled notebook jobs

To display jobs associated with this notebook, click **![Calendar icon.](<../_media/calendaricon_9f43c0_dc4457.svg>) Schedule**. The **Schedules** dialog appears, showing all jobs currently defined for this notebook. To manage jobs, click ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) at the right of a job in the list.

![Job list menu](<../_media/job_list_menu_9d7159_2f845d.png>)

From this menu, you can edit the schedule, [clone](<../07_Data_Engineering/configure_job/_index.md>) the job, view [job run details](<../07_Data_Engineering/monitor/_index.md>), pause the job, resume the job, or delete a scheduled job.

When you clone a scheduled job, a new job is created with the same parameters as the original. The new job appears in the list with the name `Clone of <initial job name>`.

How you edit a job depends on the complexity of the job's schedule. Either the Schedule dialog or the job details panel displays, allowing you to edit the schedule, cluster, parameters, and so on. See [Automate jobs with schedules and triggers](<../07_Data_Engineering/triggers.md>).

## Session restore for serverless jobs

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Restore the Python variables and Spark session from a serverless compute job run into a new interactive notebook, so you can debug a failure or explore results without rerunning the entire job. Azure Databricks captures the snapshot automatically for eligible runs. The restored notebook is a copy: edits you make in it don't change the original notebook or the job.

To restore state, you must be the run-as user for the run.

To restore state from a job run:

1. View the [job run details](<../07_Data_Engineering/monitor/_index.md>) and open the notebook view of the run.
2. Click **Clone into new notebook**, or **Debug in new notebook** on a failed run.
3. Azure Databricks creates a new notebook named `Job Run of <notebook name> at <timestamp> (Run <run ID>)` in your home folder and restores the run's Python variables and Spark session to it. A notification shows **Run state restored to notebook** when loading finishes.

Session restore rebuilds Python variables and the Spark session. State tied to the original run's process, such as I/O-related resources, might not be restored. If any state is missing, rerun the notebook's cells to rebuild it. When you debug a job run with [Genie Code](<../11_Genie/genie_code.md>), it can also restore the run's state as part of its diagnosis.

### Limitations

- Only the run-as user can restore a run's state, and only for notebook tasks.
- State is captured automatically when an eligible run fails, runs 30 minutes or longer, or is cancelled or times out. Eligible runs use serverless compute with environment version 5 or higher. The 30-minute threshold measures execution time and doesn't count time spent waiting for compute, so a run that waited for compute might not qualify even if its total time exceeds 30 minutes. State isn't captured on AI Runtime compute. Snapshots are retained for 7 days after the run completes.
- If a notebook task consumes values from upstream tasks, those inputs might be missing when you restore the run on its own, outside the workflow context.
- The restored notebook must stay attached to serverless compute. Changing the compute during the restore prevents the state from being restored.
