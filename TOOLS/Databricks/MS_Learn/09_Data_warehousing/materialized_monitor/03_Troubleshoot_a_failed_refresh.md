---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/materialized_monitor/03_Troubleshoot_a_failed_refresh"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized-monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor standalone materialized views - Troubleshoot a failed refresh

[← Monitor materialized view runs](<02_Monitor_materialized_view_runs.md>) · [Attribute costs to the SQL warehouse with custom tags →](<04_Attribute_costs_to_the_SQL_warehou.md>) · section 3/4 of [Monitor standalone materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Monitor standalone materialized views: view refresh status and history in Catalog Explorer, query the event log, and troubleshoot failed refreshes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized-monitor](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized-monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can find failing updates for materialized views (or streaming tables) by looking through the **Jobs & Pipelines** list. To troubleshoot a failed update, use the pipeline monitoring details page or the event log.

To troubleshoot a refresh that is full when you believe it should be incremental, first check that you [have row tracking enabled](<../materialized/_index.md>) for any source Delta tables. For other details about incremental refresh, see [Support for materialized view incremental refresh](<../../07_Data_Engineering/incremental_refresh/_index.md>).

You can get additional details from the pipeline monitoring page, or by querying the event log programmatically.

### Using the pipeline monitoring page

To get more details about a materialized view (or streaming table) that has failed, you can use the pipeline monitoring page to debug issues. Each materialized view has a pipeline backing it. The pipeline monitoring page includes information, such as:

- The status of the last run and the run history.
- The last run duration.
- Whether the materialized view fully or incrementally refreshed. For more details on getting your materialized view to incrementally refresh, see [Support for materialized view incremental refresh](<../../07_Data_Engineering/incremental_refresh/_index.md>).
- The event log for more detailed debugging. In the event that your materialized view failed to update or had other issues, click the [issues pane](<../../07_Data_Engineering/multi_file_editor/09_Execution_insights.md#execution-insights>) to view the logs in more detail.

To troubleshoot your materialized view:

1. In your workspace, click the ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** button on the left-navigation bar.
2. Click the name of your pipeline in the list.
3. If the update failed to run, the UI shows an error (or a list of errors) in the bottom pane.
4. Either click the button to **View Logs** or click the [issues pane](<../../07_Data_Engineering/multi_file_editor/09_Execution_insights.md#execution-insights>) to view the errors in more detail.
5. This opens the event log UI. Each error has a high-level message and summary, and a JSON tab with more details. To fix an issue with the Genie Code, click **Diagnose Error**.

For more details on the pipeline monitoring page, see [here](<../../07_Data_Engineering/monitoring_ui/_index.md>).

### Query the refresh history for a materialized view

The event log can be useful for setting up dashboards to monitor update status or duration across the workspace, or if you prefer programmatic monitoring over using the UI. Standalone materialized views do not support saving the event log to a metastore, so only the owner of the materialized view can query the event log directly.

To view the status of `REFRESH` operations on a materialized view, including current and past refreshes, query the pipeline event log:

```sql
SELECT *
FROM event_log(TABLE(<fully-qualified-table-name>))
WHERE event_type = "update_progress"
ORDER BY timestamp desc;
```

Replace `<fully-qualified-table-name>` with the fully qualified name of the materialized view, including the catalog and schema. If you are not the pipeline owner, you might need to first have a view created to query the event log. See [Query the event log programmatically](#owner-event-log).

### Query the type of refresh that occurred for a materialized view

Some queries can be incrementally refreshed. If an incremental refresh cannot be performed, a full refresh is performed instead.

To see the refresh type for a materialized view, query the event log:

```sql
SELECT timestamp, message
FROM event_log(TABLE(my_catalog.my_schema.sales))
WHERE event_type = 'planning_information'
ORDER BY timestamp desc;
```

Sample output for this command:

- - timestamp
  - message
- - `2025-03-21T22:23:16.497+00:00`
  - `Flow 'sales' has been planned to be executed as ROW_BASED.`
