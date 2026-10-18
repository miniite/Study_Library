---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/active_queries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/active-queries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor active queries

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/active-queries)

<!-- explainer:start -->
> **From Microsoft Learn** - View and analyze running queries in your Lakebase Postgres database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/active-queries](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/active-queries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Monitor active queries in your Lakebase Postgres project to track running queries, identify performance bottlenecks, and analyze query execution in real time.

## View active queries

1. From the Lakebase App, select your project.
2. In the sidebar, select a branch.
3. Go to **Monitoring**.
4. Select the **Active queries** tab.

![Query performance view](<../_media/active_queries_b4207d_43ca59.png>)

The **Active queries** view displays up to 100 currently running queries for the selected branch. Select the **Compute**, **Database**, and **Role** from the dropdowns, then use the **Refresh** button to update the list with the latest active queries.

This view queries the `pg_stat_activity` Postgres system view to show real-time query activity.

### Understanding the Active queries view

The **Active queries** table displays the following information for each running query:

- **PID:** The process ID of the Postgres backend executing the query. This unique identifier can be used to track or terminate specific queries if needed.
- **Duration:** The elapsed time the query has been running. Click the column header to sort queries by duration to identify long-running operations.
- **Query:** The SQL statement being executed. This shows the actual query text, which can help you identify performance issues or unexpected database activity.

## About pg\_stat\_activity

The **Active queries** view is powered by the `pg_stat_activity` Postgres system view, which is available in Lakebase Postgres by default. To run custom queries against the data collected by `pg_stat_activity`, you can use the [SQL Editor](<sql_editor.md>) or any Postgres client, such as `psql`.

For details on `pg_stat_activity`, see [pg\_stat\_activity](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW) in the PostgreSQL documentation.

Note

The `pg_stat_activity` system view only shows currently running queries. After a query completes, it no longer appears in the **Active queries** view.

## Additional resources

- [Monitor query performance](<query_performance.md>)
- [Monitor with pg\_stat\_statements](<pg_stat_statements.md>)
- [Connect to your project](<connect.md>)
