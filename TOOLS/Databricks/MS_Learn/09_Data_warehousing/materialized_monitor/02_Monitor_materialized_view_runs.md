---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/materialized_monitor/02_Monitor_materialized_view_runs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized-monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor standalone materialized views - Monitor materialized view runs

[← View the details of a single materialized view](<01_View_the_details_of_a_single_mater.md>) · [Troubleshoot a failed refresh →](<03_Troubleshoot_a_failed_refresh.md>) · section 2/4 of [Monitor standalone materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Monitor standalone materialized views: view refresh status and history in Catalog Explorer, query the event log, and troubleshoot failed refreshes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized-monitor](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized-monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can monitor pipeline runs across your workspace, using the **Jobs & Pipelines** page, the **Query History** page, or programmatically by querying the event log. You can also set up notifications for scheduled pipelines.

### View all materialized view runs in the UI

If you use the **Jobs & Pipelines** page to monitor the status of different orchestration jobs across your workspace, you can also track all of the materialized views and streaming tables created there. Each standalone materialized view has a pipeline backing it. To see all of the materialized views and streaming tables that you have access to:

1. Click the ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** button on the left side of your workspace.
2. Click the **Pipelines** toggle button to filter your view to only pipelines.
3. Click **Pipeline type** button and select **MV/ST** to filter to only standalone pipelines.
4. Click the **Accessible by me** filter, to show all pipelines you have access to.

You are able to see all materialized views and streaming tables created across your org, including a summary view of the recent runs statuses. Clicking the name of a pipeline opens the pipeline monitoring details page to get more information. To learn more about the pipeline monitoring details page, see [Troubleshoot a failed refresh](#troubleshoot-failed-refresh).

### View runs using query history

If you’re more familiar with the **Query History** tab, you can also use it to view all previous runs of all queries where you have at least `CAN VIEW` access to the executing SQL warehouse. You can use the query history page to access query details and query profiles that can help you identify poorly performing queries and bottlenecks in the pipeline used to run your streaming table updates. For an overview of the kind of information available for query histories and query profiles, see [Query history](<../query_history.md>) and [Query profile](<../query_profile/_index.md>).

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Workspace admins can control access to this feature from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

All statements related to materialized views appear in the query history. You can use the **Statement** drop-down filter to select any command and inspect the related queries. All `CREATE` statements are followed by a `REFRESH` statement that executes asynchronously on a pipeline. The `REFRESH` statements typically include detailed query plans that provide insights into optimizing performance.

To access `REFRESH` statements in the query history UI, use the following steps:

1. Click ![History icon.](<../../_media/historyicon_ea60e6_a426eb.svg>) **Query History** in the left sidebar.
2. Select the **REFRESH** checkbox from the **Statement** drop-down filter.
3. Click the name of the query statement to view summary details like the duration of the query and aggregated metrics.
4. Click **See query profile** to open the query profile. For details about navigating the query profile, see [Query profile](<../query_profile/_index.md>).
5. Optionally, use the links in the **Query Source** section to open the related query or pipeline.

See [CREATE MATERIALIZED VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-materialized-view).

### Get notifications for scheduled refreshes

Important

The notifications for DDL scheduled refreshes feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Workspace admins can control access to this feature from the **Previews** page by opting into the *System-Managed Job for Materialized Views & Streaming Tables* preview. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

When you create a schedule for your materialized view, you can edit it to get notifications. There are multiple ways to schedule materialized views, and getting notifications depends on which of these methods you choose:

- **Scheduled with a job**: To get notifications from a SQL task in Lakeflow Jobs, edit the task and add notifications. See [SQL task for jobs](<../../07_Data_Engineering/sql.md>).

  You have a wide range of options for the notifications to received, and how to receive them. See [Add notifications on a job](<../../07_Data_Engineering/notifications.md>)
- **Scheduled with a `SCHEDULE` clause**: To get notifications from a materialized view that is scheduled by a `SCHEDULE` clause in the SQL definition, edit it in the [Catalog Explorer](<../../06_Data_guides/catalog_explorer.md>):

  1. Open the materialized view in Catalog Explorer.
  2. On the **Overview** tab, under **Refresh schedule**, click ![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) to edit the schedule you want to receive notifications for.
  3. Under **More options**, add or modify notifications.

     You have the option to get notified via email on start, success, or failure of the scheduled refresh. By default, the owner is notified on failure only.
