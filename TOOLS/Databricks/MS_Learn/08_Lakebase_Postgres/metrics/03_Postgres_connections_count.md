---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/metrics/03_Postgres_connections_count"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metrics dashboard - Postgres connections count

[← CPU](<02_CPU.md>) · [Compute cache hit rate →](<04_Compute_cache_hit_rate.md>) · section 3/5 of [Metrics dashboard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Monitor system and database metrics for your Lakebase Postgres project using the metrics dashboard.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

![Postgres connections count metrics graph](<../../_media/metric_postgres_connections_count_3a4303_7c923f.png>)

The **Postgres connections count** graph shows the maximum number of connections, the number of idle connections, the number of active connections, and the total number of connections over time for the selected compute.

**Active**: The number of active connections for the selected compute.

Monitoring active connections helps you understand your database workload. If the number of active connections is consistently high, your database may be under heavy load, which could lead to performance issues such as slow query response times.

**Idle**: The number of idle connections for the selected compute.

Idle connections are open but not currently in use. While a few idle connections are generally harmless, a large number can consume unnecessary resources, leaving less room for active connections and potentially affecting performance. Identifying and closing unnecessary idle connections can help free up resources.

**Total**: The sum of active and idle connections for the selected compute.

**Max**: The maximum number of simultaneous connections allowed for your compute size.

The Max line helps you visualize how close you are to reaching your connection limit. When your Total connections approach the Max line, consider:

- Increasing your compute size to allow for more connections
- Optimizing your application's connection management (using connection pooling, closing unused connections promptly, and avoiding long-lived idle connections)

The connection limit is defined by the Postgres `max_connections` setting and is determined by your compute size configuration. For a complete list of max connections by compute size, see [Compute specifications](<../manage_computes/_index.md>).

## Database size

![Database size metrics graph](<../../_media/metric_database_size_da0840_84f3e3.png>)

The **Database size** graph shows the size of your actual data for the selected database or all databases on the selected branch.

When a database reaches its [storage quota](<../manage_projects.md#storage-quota>), write performance drops.

Note

Logical size represents the size of your data as reported by Postgres, including tables and indexes.

Note

Database size metrics are only displayed while your compute is active. When your compute is idle, database size values are not reported, and the graph shows zero even though data may be present.

## Deadlocks

![Deadlocks metrics graph](<../../_media/metric_deadlocks_604027_18836a.png>)

The **Deadlocks** graph shows a count of deadlocks over time.

Deadlocks occur when two or more transactions simultaneously block each other by holding resources the other transactions need, creating a cycle of dependencies that prevents any transaction from proceeding. This can lead to performance issues or application errors. To learn more about deadlocks in Postgres, refer to the [PostgreSQL documentation on deadlocks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS).

## Rows

![Rows metrics graph](<../../_media/metric_rows_32bd6f_092b8b.png>)

The **Rows** graph shows the number of rows deleted, updated, and inserted over time. Row metrics reset to zero whenever your compute restarts.

Tracking rows inserted, updated, and deleted over time provides insights into your database's activity patterns. You can use this data to identify trends or irregularities, such as insert spikes or an unusual number of deletions.

Note

Row metrics only capture row-level changes (INSERT, UPDATE, DELETE) and exclude table-level operations such as TRUNCATE.
