---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/materialized_monitor/01_View_the_details_of_a_single_mater"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized-monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor standalone materialized views - View the details of a single materialized view

[← overview](<_index.md>) · [Monitor materialized view runs →](<02_Monitor_materialized_view_runs.md>) · section 1/4 of [Monitor standalone materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Monitor standalone materialized views: view refresh status and history in Catalog Explorer, query the event log, and troubleshoot failed refreshes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized-monitor](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized-monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can view the details of a single materialized view by using the Catalog Explorer, or programmatically, with the `DESCRIBE EXTENDED` operation. You can also query the event log for details of the refresh history of a materialized view.

### View details in Catalog Explorer

You can access information about your materialized view by [viewing it in Catalog Explorer](<../materialized_configure.md#view-mv-in-catalog-explorer>). In Catalog Explorer, you can see the last refresh status and any refresh schedules created in SQL. For details on schedules created in SQL, see [CREATE MATERIALIZED VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-materialized-view).

The Catalog Explorer shows details for each materialized view in a right-side pane, including:

1. **Current refresh status** and last run time. To see more details about the update, including run duration, any detailed errors, and the [refresh type](<../../07_Data_Engineering/incremental_refresh/_index.md>) (including whether the materialized view was fully or incrementally refreshed and why), click **See refresh details**.
2. **Refresh Schedule**. If the materialized view has a schedule set via SQL, the schedule is shown. To update the schedule, use [ALTER MATERIALIZED VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-materialized-view).
3. **Tags**. To add custom [tags](<../../06_Data_guides/tags/_index.md>), click **Add tags**. Tags are not automatically used to attribute costs, but you can manually create a query to connect custom tags to your costs. For details, see [Attribute costs to the SQL warehouse with custom tags](#costs-with-custom-tags).

There are properties of the materialized view that are not available in Catalog Explorer. For those properties, or to get the information programmatically, you can use the `DESCRIBE EXTENDED` command.

### View details with `DESCRIBE EXTENDED`

Note

The `DESCRIBE EXTENDED` command is not supported on dedicated compute. You must use standard compute to run `DESCRIBE EXTENDED` on a materialized view.

You can view details about a materialized view programmatically by using the `DESCRIBE EXTENDED` command. This includes details beyond what you get from the Catalog Explorer. They include:

- The status of the latest completed refresh.
- The refresh schedule.
- The columns of the materialized view.
- The refresh type of the materialized view (not available in Catalog Explorer).
- The data size for the materialized view, in total bytes (not available in Catalog Explorer).
- The storage location of the materialized view (not available in Catalog Explorer).
- Some information is only included in the result when enabled:
  - Clustering columns, if enabled.
  - Whether deletion vectors are enabled (only shown when `true`).
  - Whether row tracking is enabled (only shown when `true`).

```sql
-- As table:
DESCRIBE TABLE EXTENDED sales;

-- As a single JSON object:
DESCRIBE TABLE EXTENDED sales AS JSON;
```

### Query the event log programmatically

To get details about the refresh history for a materialized view, or the details as a refresh is happening, you can query the event log programmatically.

As the pipeline owner, you can create a *view* to allow others to query the event log for your pipeline. The following query creates a view that others can use to query the event log. This query uses the `TABLE` value function to query the correct event log table.

```sql
CREATE VIEW my_event_log_view AS
  SELECT *
  FROM event_log(TABLE(<catalog_name>.<schema_name>.<mv_name>));
```

To query the event log view, use a query like the following.

```sql
SELECT *
  FROM my_event_log_view
  WHERE event_type = "update_progress"
  ORDER BY timestamp desc;
```

To query the event log directly as the pipeline owner, you do not need to create a view. You can use the `TABLE` value function and query the data directly, such as the following sample query.

```sql
SELECT *
  FROM event_log(TABLE(<catalog_name>.<schema_name>.<mv_name>))
  WHERE event_type = "update_progress"
  ORDER BY timestamp desc;
```

For a full list of sample queries using the event log, see [Basic query examples](<../../07_Data_Engineering/monitor_event_logs/02_Basic_query_examples.md#basic-query-examples>).
