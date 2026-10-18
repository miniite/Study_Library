---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/create_recurring_job/02_Step_2_Create_a_job_to_schedule_th"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/create-recurring-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up a recurring query with backfill support using Lakeflow Jobs - Step 2: Create a job to schedule the query

[← Prerequisite + Step 1: Create a query](<01_Prerequisite_Step_1_Create_a_query.md>) · [Step 3: Run a backfill for older data →](<03_Step_3_Run_a_backfill_for_older_da.md>) · section 2/3 of [Set up a recurring query with backfill support using Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Set up a recurring, parameterized query with backfill support in Lakeflow Jobs by scheduling a SQL query that processes a daily time range.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/create-recurring-job](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/create-recurring-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In your workspace, click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** in the sidebar.
2. Click **Create**, then **Job**.
3. Click the **Notebook** tile to configure the first task. If the **Notebook** tile is not available, click **Add another task type** and search for **Notebook**.
4. (Optional) Replace the name of the job, which defaults to `New Job <date-time>`, with your job name.
5. In the **Task name** field, enter a name for the task; for example, `tutorial-databricks-spend`.
6. If necessary, select **Notebook** from the **Type** drop-down menu.
7. In the **Source** drop-down menu, select **Workspace**, which allows you to use a notebook you saved previously.
8. For **Path**, use the file browser to find the first notebook you created, click the notebook name, and click **Confirm**.
9. Click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add** in the **Parameters** section. Add the `lookback_days` parameter, with a **Value** of `1`.
10. Click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add** in the **Parameters** section. Add the `data_interval_end` parameter. Click **{ }** next to the **Value** to see a list of parameterized values. Select `{{job.trigger.time.iso_date}}` from the list to insert it for the value.

    This passes the date the job run was triggered for as a parameter.

    Note

    You could also use `{{job.trigger.time.iso_datetime}}` to pass the time, if you had a query that looked back for a smaller amount of time, like one hour instead of one day. In this case, either option works in our query, but `iso_date` shows the intent of the parameter.
11. Click **Save task**.
12. On the details pane to the right of the task, under **Schedules & Triggers**, click **Add trigger**.
13. Under **Trigger type** choose **Scheduled**.
14. Keep the defaults of an active trigger that runs once per day.
15. Click **Save**.

Your job now runs your query daily. By default, this runs at the same time of day that you created the trigger. You can edit the trigger, and select the **Advanced** trigger type to set a specific time.

Note

If you do not want to incur the charges of having this tutorial job run daily, you can click ![Pause icon.](<../../_media/pauseicon_4cd947_6b2830.svg>) **Pause** under the schedule you just created. This keeps the schedule, but it does not run until you unpause it. You can always run it manually at any time.

Next run a backfill to load older data into the table.
