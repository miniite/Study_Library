---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/pg_stat_statements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/pg-stat-statements"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor with pg_stat_statements

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/pg-stat-statements)

<!-- explainer:start -->
> **From Microsoft Learn** - Monitor query performance using the pg\_stat\_statements Postgres extension to track execution statistics for all SQL statements.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/pg-stat-statements](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/pg-stat-statements); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`pg_stat_statements` is a Postgres extension that provides a detailed statistical view of SQL statement execution within your Lakebase Postgres database. It tracks information such as execution counts, total and average execution times, and more, helping you analyze and optimize SQL query performance.

## When to use pg\_stat\_statements

Use `pg_stat_statements` when you need:

- Detailed query execution statistics and performance metrics
- Identification of slow or frequently executed queries
- Query performance analysis and optimization insights
- Database workload analysis and capacity planning
- Integration with custom monitoring tools and dashboards

## Enable pg\_stat\_statements

The `pg_stat_statements` extension is available in Lakebase Postgres. To enable it:

1. Connect to your database using the SQL editor or a Postgres client.
2. Run the following SQL command to create the extension:

   ```sql
   CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
   ```
3. The extension begins collecting statistics immediately after creation.

## Data persistence

Statistics collected by the `pg_stat_statements` extension are stored in memory and aren't retained when your Lakebase compute is suspended or restarted. For example, if your compute scales down due to inactivity, any existing statistics are lost. New statistics are gathered once your compute restarts.

This behavior means that:

- Statistics reset after compute restarts or suspensions
- Long-running performance analysis requires consistent compute availability
- You may want to export important statistics before planned maintenance or restarts

Note

Consider running your monitoring queries regularly and storing results externally if you need historical performance data across compute lifecycle events.

Learn more: [Postgres extensions](<extensions/_index.md>)

## Query execution statistics

After enabling the extension, you can query execution statistics using the `pg_stat_statements` view. This view contains one row per distinct database query, showing various statistics:

```sql
SELECT * FROM pg_stat_statements LIMIT 10;
```

The view contains details like:

| userid | dbid | queryid | query | calls |
| --- | --- | --- | --- | --- |
| 16391 | 16384 | -9047282044438606287 | SELECT \* FROM users; | 10 |

For a complete list of columns and descriptions, see the [PostgreSQL documentation](https://www.postgresql.org/docs/16/pgstatstatements.html#PGSTATSTATEMENTS-PG-STAT-STATEMENTS).

## Key monitoring queries

Use these queries to analyze your database performance:

### Find slowest queries

This query identifies queries with the highest average execution time, which can indicate inefficient queries that need optimization:

```sql
SELECT
    query,
    calls,
    total_exec_time,
    mean_exec_time,
    (total_exec_time / calls) AS avg_time_ms
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 20;
```

### Find most frequently executed queries

The most frequently executed queries are often critical paths and optimization candidates. This query includes cache hit ratios to help identify queries that might benefit from better indexing:

```sql
SELECT
    query,
    calls,
    total_exec_time,
    rows,
    100.0 * shared_blks_hit / nullif(shared_blks_hit + shared_blks_read, 0) AS hit_percent
FROM pg_stat_statements
ORDER BY calls DESC
LIMIT 20;
```

### Find queries with highest I/O

This query identifies queries that perform the most disk I/O operations, which can impact overall database performance:

```sql
SELECT
    query,
    calls,
    shared_blks_read + shared_blks_written AS total_io,
    shared_blks_read,
    shared_blks_written
FROM pg_stat_statements
ORDER BY (shared_blks_read + shared_blks_written) DESC
LIMIT 20;
```

### Find most time-consuming queries

This query identifies queries that consume the most total execution time across all runs:

```sql
SELECT
    query,
    calls,
    total_exec_time,
    mean_exec_time,
    rows
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

### Find queries that return many rows

This query identifies queries that return large result sets, which might benefit from pagination or filtering:

```sql
SELECT
    query,
    calls,
    rows,
    (rows / calls) AS avg_rows_per_call
FROM pg_stat_statements
ORDER BY rows DESC
LIMIT 10;
```

## Reset statistics

To reset the statistics collected by `pg_stat_statements`:

Note

Only `databricks_superuser` roles have the privilege required to execute this function. The default role created with a Lakebase project is granted membership in the `databricks_superuser` role. Roles created in the Lakebase App can optionally be granted this membership.

```sql
SELECT pg_stat_statements_reset();
```

This function clears all accumulated statistical data, such as execution times and counts for SQL statements, and begins collecting fresh data. It's particularly useful when you want to start fresh with collecting performance statistics.

## Resources

Learn more: [PostgreSQL documentation](https://www.postgresql.org/docs/16/pgstatstatements.html)
