---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitoring_ui/01_Add_email_notifications_for_pipeli"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitoring-ui"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor pipelines in the UI - Add email notifications for pipeline events + View pipelines in the UI

[← overview](<_index.md>) · [Debug a failed pipeline update →](<02_Debug_a_failed_pipeline_update.md>) · section 1/3 of [Monitor pipelines in the UI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Monitor Lakeflow pipelines in the UI: update progress, email notifications, the pipeline graph, dataset details, update history, and streaming metrics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitoring-ui](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitoring-ui); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Add email notifications for pipeline events

You can configure one or more email addresses to receive notifications when the following occurs:

- A pipeline update completes successfully.
- A pipeline update fails, either with a retryable or a non-retryable error. Select this option to receive a notification for all pipeline failures.
- A pipeline update fails with a non-retryable (fatal) error. Select this option to receive a notification only when a non-retryable error occurs.
- A single data flow fails.

To configure email notifications, edit the settings for a pipeline. See [Notifications](<../multi_file_editor/_index.md>).

Note

Create custom responses to events, including notifications or custom handling, by using Python [event hooks](<../event_hooks.md>).

Find your pipeline from the ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** option in the workspace sidebar. This opens the **Jobs & pipelines** page, where you can view information about each job and pipeline you have access to. Click the name of a pipeline to open the pipeline monitoring page. To edit the job or pipeline, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) menu and choose **Edit**.

Note

Jobs and different pipeline types have different editors. The **Edit** option opens the correct editor for the object you select.

### Use the Jobs & pipelines list

To view the list of pipelines you have access to, click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** in the sidebar. The **Jobs & pipelines** tab lists information about all available jobs and pipelines, such as the creator, the trigger (if any), and the result of the last five runs.

Clicking the name of a pipeline or job takes you to the monitoring page for that pipeline or job. To edit the pipeline or job, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>), then select **Edit**.

To change the columns displayed in the list, click ![Column settings icon](<../../_media/columnsicon_bf1b2b_3a5af5.svg>) and select or deselect columns. For example, to add the `Pipeline Type` as a column, select that column to view.

You can filter jobs in the **Jobs & pipelines** list as shown in the following screenshot.

![Pipelines list view with callouts.](<../../_media/jobs_list_screenshot_df3894_f77313.png>)

1. **Text search**: keyword search is supported for the **Name** and **ID** fields. To search for a tag created with a key and value, you can search by the key, the value, or both the key and value. For example, for a tag with the key `department` and the value `finance`, you can search for `department` or `finance` to find matching jobs. To search by the key and value, enter the key and value separated by a colon (for example, `department:finance`).
2. **Type**: filter by **Jobs**, **Pipelines**, or **All**. If you select **Pipelines** you can also filter by **Pipeline type**, which includes ETL and Ingestion pipelines.
3. **Owner**: show only the jobs you own.
4. **Favorites**: show jobs you have marked as favorites.
5. **Tags**: Use [tags](<../configure_job/_index.md>). To search by tag you can use the tags drop-down menu to filter for up to five tags at the same time or directly use the keyword search.
6. **Run as**: Filter by up to two `run as` values.

To start a job or a pipeline, click the ![Play Icon](<../../_media/playicon_38fb6a_76d05f.svg>) play button. To stop a job or a pipeline, click the ![Stop Icon](<../../_media/stopicon_12bb55_575b45.svg>) stop button. To access other actions, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>). For example, you can edit or delete the job or pipeline, or access settings for a pipeline from that menu.

### Pipeline details available in the monitoring page

Note

The **Unified Runs List** preview adds pipeline runs to the jobs run list. For details on the changes with that preview enabled, and how to enable it, see [Changes in the Unified Runs List preview](#unified-preview).

Clicking the name of a pipeline in the **Jobs & Pipelines** page shows the monitoring page for that pipeline. From here you can start a pipeline run, and view previous run details.

The pipeline graph, also called the directed acyclic graph (DAG), appears as soon as an update to a pipeline has successfully started. Arrows represent dependencies between datasets in your pipeline. By default, the pipeline monitoring page shows the most recent update for the table, but you can select older updates from a drop-down menu.

The right pane shows pipeline details at the top, including the pipeline ID, compute cost, product edition, and channel. Update details appear below the pipeline details. To access the pipeline source code, click **Edit pipeline** at the top of the page. To navigate to the code for a specific table, hover over the table in the pipeline graph and click ![File code icon.](<../../_media/filecodeicon_5dcb8c_3f25f3.svg>) **Navigate to code**.

To see a tabular view of datasets, click the **List** tab. The **List** view allows you to see all datasets in your pipeline represented as a row in a table and is useful when your pipeline graph is too large to visualize in the **Graph** view. You can control the datasets displayed in the table using multiple filters such as dataset name, type, and status. To switch back to the pipeline graph, click **Graph**.

The **Run as** user is the pipeline owner, and pipeline updates run with this user's permissions. To change the `run as` user, click **Permissions** and change the pipeline owner.

Note

**Update run behavior**: Updates triggered by a schedule, the Pipelines API, or continuous pipelines use automatic retry and restart behavior. This includes continuous pipeline updates started from the monitoring UI or the pipeline editor. Updates for non-continuous pipelines started from the monitoring UI or the pipeline editor use fast-start, debugging-focused behavior. To override the behavior for a specific non-continuous pipeline run, use the **Run now with different settings** option in the drop-down. For more information, see [Update run behavior](<../updates/_index.md>).

**Event log**: When a pipeline update has errors, the errors appear in the bottom pane with a **View logs** button to access the event log for that run. The event log is also available by selecting ![Reader mode icon.](<../../_media/readermodeicon_c0b12b_c8f865.svg>) **View event log** from the run details in the right pane. When running an update in the Lakeflow Pipelines Editor, navigate to the **Issues** pane at the bottom of the editor, then click **View logs** or the **Open in logs** button next to any error. For more details, see [Lakeflow Pipelines Editor](<../multi_file_editor/_index.md>) and [Pipeline setting for event log](<../multi_file_editor/_index.md>).

#### Changes in the Unified Runs List preview

If you have the **Unified Runs List** preview enabled, you can see pipeline run updates in the **Jobs & Pipelines** page.

Important

Unified runs list is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Workspaces are opted into the preview by default.

To disable **Unified Runs List**, a workspace admin must opt out of the preview. For details on opting in or out of a preview, see  [Manage account-level previews](<../../25_Administration/manage_previews.md#account>).

To access the unified runs list, either select ![Checklist icon.](<../../_media/checklisticon_c5389e_3ab4b4.svg>) Runs from the workspace sidebar, or Click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines**, then choose the **Runs** tab.

The tab shows a list of recent runs over the last 60 days. A graph showing success and failure of runs over the last 48 hours is displayed first, in the following cases:

- You are filtered to just **Jobs** or **Pipelines**.
- You are an admin, or filter to only runs `Run as: Me`
- Runs can take up to an hour to show on the graph.

You can filter the list and the graph by:

- **Name** of the job or pipeline.
- **All**, **Jobs**, or **Pipelines**.
- **Pipeline type** (ETL, Ingestion, MV/ST, or Database Table Sync).
- The **Run as** user.
- The run **Start time** (within the last 48 hours).
- The **Run status**.
- The **Error code** for failed runs.

Besides the above, you can view the following columns in the list:

- **End time**
- **Run ID**
- Whether the run was **Launched** manually or by a schedule.
- Run **Duration**.
- **Run parameters**.

To change the columns displayed in the runs list, click ![Columns icon.](<../../_media/columnsicon_ef68b3_b2b3a0.svg>) and select or deselect columns.

Clicking the **Start time**, **End time**, or **Name** of a pipeline run takes you to the [monitoring page](#pipeline-details) for the pipeline.

When a pipeline is actively running, you can stop the run by clicking the ![Stop icon.](<../../_media/stopicon_65c8a2_2d575e.svg>) stop button. At any time, you can also click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) menu button on the row for the run, and choose **Edit pipeline** to view the pipeline in the editor.

### View dataset details

Clicking on a dataset in the pipeline graph or dataset list shows information about the dataset in the bottom pane. The right pane continues to show pipeline and update details.

- **Schema**: Choose the table in the **Tables** tab of the bottom pane, then select **Columns**.
- **Data quality metrics**: Viewable in the bottom pane when a table is selected.
- **Source code**: To navigate to the code for a specific table, hover over the table in the pipeline graph and click the ![File code icon.](<../../_media/filecodeicon_5dcb8c_3f25f3.svg>) **Navigate to code** button.
- **Query history**: Choose **Performance** in the bottom pane.
- **Table comments**: Table comments are not available from the pipeline details page. To view table comments, open the table in Catalog Explorer. To navigate directly to the table, hover over it in the pipeline graph, click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>), then click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **View in catalog**. To access Catalog Explorer from the tables list in the bottom pane, click the ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) icon.

### View update history

To view the history and status of pipeline updates, click the update history drop-down menu in the top bar.

Select the update in the drop-down menu to view the graph, details, and events for an update. To return to the latest update, click **Show the latest update**.

Note

Pipelines retain 60 days of past updates. Updates older than the retention window no longer appear here but remain in the [event log](<../monitor_event_logs/_index.md>).
