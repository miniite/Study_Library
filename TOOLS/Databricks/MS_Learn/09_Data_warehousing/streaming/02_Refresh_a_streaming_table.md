---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/streaming/02_Refresh_a_streaming_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use standalone streaming tables - Refresh a streaming table

[← Requirements + Create streaming tables](<01_Requirements_Create_streaming_tabl.md>) · [Control access to streaming tables →](<03_Control_access_to_streaming_tables.md>) · section 2/5 of [Use standalone streaming tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Create, refresh, and monitor standalone streaming tables with `CREATE OR REFRESH STREAMING TABLE`, including Auto Loader ingestion and AUTO CDC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Streaming tables automatically create and use serverless pipelines to process refresh operations. The refresh is managed by the pipeline and the update is monitored by the Databricks SQL warehouse used to create the streaming table. Streaming tables can be updated using a pipeline that runs on a [schedule](<../schedule_refreshes/_index.md>).

Even if you have a scheduled refresh, you can call a manual refresh at any time. Refreshes are handled by the same pipeline that was automatically created along with the streaming table.

To refresh a streaming table:

```sql
REFRESH STREAMING TABLE sales;
```

You can check the status of the latest refresh with [DESCRIBE TABLE EXTENDED](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-table).

Note

You might need to refresh your streaming table before using [time travel](<../../21_Tables/history/03_Time_travel.md#time-travel>) queries.

To learn how to schedule a refresh, see [Schedule refreshes](<../schedule_refreshes/_index.md>). Scheduled refreshes can have update [notifications](<../schedule_refreshes/_index.md>), and you can set the [performance mode](<../schedule_refreshes/_index.md>) for the refresh.

### How refresh works

A streaming table refresh only evaluates new rows that have arrived after the last update, and appends only the new data.

Each refresh uses the current definition of the streaming table to process this new data. Modifying a streaming table definition does not automatically recalculate existing data. If a modification is incompatible with existing data (for example, changing a data type), the next refresh fails with an error.

The following examples explain how changes to a streaming table definition affect refresh behavior:

- Removing a filter does not reprocess previously filtered rows.
- Changing column projections does not affect how existing data was processed.
- Joins with static snapshots use the snapshot state at the time of the initial processing. Late-arriving data that would have matched with the updated snapshot is ignored. This can lead to facts being dropped if dimensions are late.
- Modifying the CAST of an existing column results in an error.

If your data changes in a way that cannot be supported in the existing streaming table, you can perform a full refresh.

### Fully refresh a streaming table

Full refreshes re-process all data available in the source with the latest definition. It is not recommended to call full refreshes on sources that don't keep the entire history of the data or have short retention periods, such as Kafka, because the full refresh truncates the existing data. You might not be able to recover old data if the data is no longer available in the source.

For example:

```sql
REFRESH STREAMING TABLE sales FULL;
```

### Schedule and monitor refreshes

You can refresh a streaming table automatically on a schedule or when upstream data changes, and you can configure refresh timeouts, notifications, and performance modes. See [Schedule refreshes](<../schedule_refreshes/_index.md>).
