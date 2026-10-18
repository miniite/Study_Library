---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/materialized/03_Refresh_a_materialized_view"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use standalone materialized views - Refresh a materialized view

[← Create a materialized view](<02_Create_a_materialized_view.md>) · [Permanently delete records from a materialized view with deletion vectors enabled →](<04_Permanently_delete_records_from_a.md>) · section 3/7 of [Use standalone materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Create, refresh, and query standalone materialized views with `CREATE MATERIALIZED VIEW` to precompute results and speed up analytical queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Refreshing a materialized view updates the view to reflect the latest changes to the base table at the time of the refresh.

When you define a materialized view, the `CREATE OR REPLACE MATERIALIZED VIEW` statement is used both to create the view, and to refresh it for any scheduled refreshes. You can also use the `REFRESH MATERIALIZED VIEW` statement to refresh the materialized view without needing to supply the query again. See [REFRESH (MATERIALIZED VIEW or STREAMING TABLE)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-refresh-full) for details on the SQL syntax and parameters for this command. To learn more about the types of materialized views that can be incrementally refreshed, see [Incremental refresh for materialized views](<../../07_Data_Engineering/incremental_refresh/_index.md>).

To submit a refresh statement, use the SQL editor in the Azure Databricks UI, a notebook attached to a SQL warehouse, the [Databricks SQL CLI](<../../23_Developers/databricks_sql_cli/_index.md>), or the [Databricks SQL API](<../../23_Developers/sql_execution_tutorial/_index.md>).

The owner, and any user who has been granted the `REFRESH` privilege on the table, can refresh the materialized view.

The following example refreshes the `mv1` materialized view:

```sql
REFRESH MATERIALIZED VIEW mv1;
```

The operation is synchronous by default, meaning that the command blocks until the refresh operation is complete. To refresh [asynchronously](#async), you can add the `ASYNC` keyword:

```sql
REFRESH MATERIALIZED VIEW mv1 ASYNC;
```

To learn how to schedule a refresh, see [Schedule refreshes](<../schedule_refreshes/_index.md>).

### How are standalone materialized views refreshed?

Materialized views automatically create and use serverless pipelines to process refresh operations. The refresh is managed by the pipeline and the update is monitored by the Databricks SQL warehouse used to create the materialized view. Materialized views can be updated using a pipeline that runs on a [schedule](<../schedule_refreshes/_index.md>). Standalone materialized views run only in triggered mode. See [Triggered vs. continuous pipeline mode](<../../07_Data_Engineering/pipeline_mode.md>).

Scheduled refreshes can have update [notifications](<../schedule_refreshes/_index.md>), and you can set the [performance mode](<../schedule_refreshes/_index.md>) for the refresh.

#### Incremental refresh

Materialized views are refreshed using one of two methods.

- **Incremental refresh** - The system evaluates the view's query to identify changes that happened after the last update and merges only the new or modified data.
- **Full refresh** - If an incremental refresh can't be performed or is not cost-effective, the system runs the entire query and replaces the existing data in the materialized view with the new results.

The structure of the query and the type of source data determine whether incremental refresh is supported. To support incremental refresh, source data should be stored in Delta tables with row tracking enabled. Enabling change data feed is recommended for better incremental refresh performance. To see if a query is incrementalizable, use the Databricks SQL [EXPLAIN CREATE MATERIALIZED VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-explain-materialized-view) statement. After you create a materialized view, you can monitor its refresh behavior to verify whether it is updated incrementally or through a full refresh.

By default, Azure Databricks uses a cost model to choose the more cost-effective option between full and incremental refresh. You can override this behavior to prefer either incremental or full refreshes by setting a `REFRESH POLICY` in your SQL definition of the materialized view.

For details on refresh types, and how to optimize for incremental refreshes, see [Incremental refresh for materialized views](<../../07_Data_Engineering/incremental_refresh/_index.md>).

### Asynchronous refreshes

By default, refresh operations are performed synchronously. You can also set a refresh operation to occur asynchronously. This can be set using the refresh command with the `ASYNC` keyword. See [REFRESH (MATERIALIZED VIEW or STREAMING TABLE)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-refresh-full). The behavior associated with each approach is as follows:

- **Synchronous**: A synchronous refresh prevents other operations from proceeding until the refresh is complete. If the result is needed for the next step, such as when sequencing refresh operations in orchestration tools like Lakeflow Jobs, use a synchronous refresh. To orchestrate materialized views with a job, use the **SQL** task type. See [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>).
- **Asynchronous**: An asynchronous refresh starts a background job on serverless compute when a materialized view refresh begins, allowing the command to return before the data load completes. This refresh type can save on cost because the operation doesn't necessarily hold compute capacity in the warehouse where the command is initiated. If the refresh becomes idle and no other tasks are running, the warehouse can shut down while the refresh uses other available compute. Additionally, asynchronous refreshes support starting multiple operations in parallel.
