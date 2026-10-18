---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/monitoring_performance_by_using_the_query_sto/05_Find_waiting_queries"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor performance by using the Query Store - Find waiting queries

[← Use the Regressed Queries feature](<04_Use_the_Regressed_Queries_feature.md>) · [Related views, functions, and procedures →](<06_Related_views_functions_and_proced.md>) · section 5/7 of [Monitor performance by using the Query Store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Query Store provides insight on query plan choice and performance for SQL Server, Azure SQL Database, Azure SQL Managed Instance, and Azure Synapse Analytics. Query Store captures history of queries, plans, and runtime statistics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Starting with SQL Server 2017 (14.x) and Azure SQL Database, wait statistics per query over time are available in Query Store.

In Query Store, wait types are combined into **wait categories**. The mapping of wait categories to wait types is available in [sys.query_store_wait_stats (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-wait-stats-transact-sql#wait-categories-mapping-table).

Select **Query Wait Statistics** to open the **Query Wait Statistics** pane in SQL Server Management Studio 18.0 or higher versions. The Query Wait Statistics pane shows you a bar chart containing the top wait categories in the Query Store. Use the dropdown list at the top to select an aggregate criteria for the wait time: avg, max, min, std dev, and **total** (default).

![Screenshot of the SQL Server Query Wait Statistics report in SSMS Object Explorer.](<../../../_media/query_store_waits_225e50.png>)

Select a wait category by selecting on the bar and a detail view on the selected wait category displays. This new bar chart contains the queries that contributed to that wait category.

![Screenshot of the SQL Server Query Wait Statistics detail view in SSMS Object Explorer.](<../../../_media/query_store_waits_detail_b1e378.png>)

Use the dropdown list at the top to filter queries based on various wait time criteria for the selected wait category: avg, max, min, std dev, and **total** (default). Select a plan to see the graphical query plan. Buttons are available to view the source query, force, and unforce a query plan, and refresh the display.

**Wait categories** are combining different wait types into buckets similar by nature. Different wait categories require a different follow-up analysis to resolve the issue, but wait types from the same category lead to very similar troubleshooting experiences, and providing the affected query on top of waits would be the missing piece to complete most such investigations successfully.

Here are some examples how you can get more insights into your workload before and after introducing wait categories in Query Store:

| Previous experience | New experience | Action |
| --- | --- | --- |
| High RESOURCE_SEMAPHORE waits per database | High Memory waits in Query Store for specific queries | Find the top memory consuming queries in Query Store. These queries are probably delaying further progress of the affected queries. Consider using MAX_GRANT_PERCENT query hint for these queries, or for the affected queries. |
| High LCK_M_X waits per database | High Lock waits in Query Store for specific queries | Check the query texts for the affected queries and identify the target entities. Look in Query Store for other queries modifying the same entity, which are executed frequently and/or have high duration. After identifying these queries, consider changing the application logic to improve concurrency, or use a less restrictive isolation level. |
| High PAGEIOLATCH_SH waits per database | High Buffer `IO` waits in Query Store for specific queries | Find the queries with a high number of physical reads in Query Store. If they match the queries with high `IO` waits, consider introducing an index on the underlying entity, in order to do seeks instead of scans, and thus minimize the `IO` overhead of the queries. |
| High SOS_SCHEDULER_YIELD waits per database | High CPU waits in Query Store for specific queries | Find the top CPU consuming queries in Query Store. Among them, identify the queries for which high CPU trend correlates with high CPU waits for the affected queries. Focus on optimizing those queries - there could be a plan regression, or perhaps a missing index. |

<a id="Options"></a>

## Configuration options

For the available options to configure Query Store parameters, see [ALTER DATABASE SET options (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#query-store).

Query the `sys.database_query_store_options` view to determine the current options of the Query Store. For more information about the values, see [sys.database_query_store_options](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-query-store-options-transact-sql).

For examples about setting configuration options using Transact-SQL statements, see [Option Management](#OptionMgmt).

> **Note**
> For Azure Synapse Analytics, the Query Store can be enabled as on other platforms but additional configuration options aren't supported.

<a id="Related"></a>
