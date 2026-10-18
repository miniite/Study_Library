---
id: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/live_query_statistics"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/live-query-statistics"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Live query statistics

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/live-query-statistics)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to view the live execution plan of an active query in SQL Server Management Studio. Use the execution statistics to debug query performance issues.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/live-query-statistics](https://learn.microsoft.com/en-us/sql/relational-databases/performance/live-query-statistics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

SQL Server Management Studio provides the ability to view the live execution plan of an active query. This live query plan provides real-time insights into the query execution process as the controls flow from one [query plan operator](<showplan_logical_and_physical_operators_refer/_index.md>) to another. The live query plan displays the overall query progress and operator-level run-time execution statistics such as the number of rows produced, elapsed time, operator progress, and more. 

Because you can access this data in real time without needing to wait for the query to complete, these execution statistics are extremely useful for debugging query performance problems. 

Internally, live query statistics use the [sys.dm_exec_query_profiles](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-query-profiles-transact-sql) DMV.

> **Warning**
> This feature is primarily intended for troubleshooting purposes. Using this feature can moderately slow the overall query performance, especially in SQL Server 2014 (12.x). For more information, see [Query Profiling Infrastructure](<query_profiling_infrastructure/_index.md>).  
> You can use this feature with the [Transact-SQL debugger](https://learn.microsoft.com/en-us/sql/ssdt/debugger/configure-firewall-rules-before-running-tsql-debugger).  

<a id="to-view-live-query-statistics-for-one-query"></a>

## View live query statistics for one query

1. To view the live query execution plan, on the tools menu, select the **Include Live Query Statistics** icon.

     ![Screenshot from SQL Server Management Studio, showing the Live Query Stats button on toolbar.](<../../_media/livequerystatstoolbar_58714b.png>)  

     You can also access the live query execution plan by right-clicking on a selected query in Management Studio and then selecting **Include Live Query Statistics**.    

     ![Screenshot from SQL Server Management Studio, showing the Live Query Stats button on popup menu.](<../../_media/livequerystatsmenu_6905c9.png>)  

1. Execute the query. The live query plan displays the overall query progress and the run-time execution statistics (for example, elapsed time or progress) for the query plan operators. The query progress information and execution statistics are periodically updated while query execution is in progress. Use this information to understand the overall query execution process and to debug long running queries, queries that run indefinitely, queries that cause `tempdb` overflow, and timeouts.      

     ![Screenshot from SQL Server Management Studio, showing the Live Query Stats button in showplan.](<../../_media/livequerystatsplan_2ed714.png>)  

<a id="to-view-live-query-statistics-for-any-query"></a>

## View live query statistics for any query

You can also access the live execution plan from **[Activity Monitor](<../../07_Monitoring_and_Troubleshooting/Performance_Monitoring/activity_monitor.md>)** by right-clicking any query in the **Processes** or **Active Expensive Queries** table.  

![Screenshot of Live Query Stats button in Activity Monitor.](<../../_media/livequerystatsactmon_955ae4.png>)  

## Remarks

You must enable the statistics profile infrastructure before live query statistics can capture information about the progress of queries. Depending on the version, the overhead can be significant. For more information about this overhead, see [Query Profiling Infrastructure](<query_profiling_infrastructure/_index.md>).

## Permissions

- To populate the **Live Query Statistics** results page, you need the database level `SHOWPLAN` permission, and any permissions necessary to execute the query.
- On SQL Server, you need the server level `VIEW SERVER STATE` permission to see the live statistics.  
- On SQL Database Premium Tiers, you need the `VIEW DATABASE STATE` permission in the database to see the live statistics. On SQL Database Standard and Basic Tiers, you need the **Server admin** or **Microsoft Entra admin** account to see the live statistics.

> **Note**
> [Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/new-name) was previously known as Azure Active Directory (Azure AD).

## Related content

- [Execution plan overview](<execution_plans.md>)
- [Query processing architecture guide](<../Query_Optimizer/query_processing_architecture_guide/_index.md>)
- [Monitor and Tune for Performance](<../../07_Monitoring_and_Troubleshooting/Performance_Monitoring/monitor_and_tune_for_performance.md>)
- [Performance monitoring and tuning tools](<../../07_Monitoring_and_Troubleshooting/Performance_Monitoring/performance_monitoring_and_tuning_tools/_index.md>)
- [Open Activity Monitor in SQL Server Management Studio (SSMS)](<../../07_Monitoring_and_Troubleshooting/Performance_Monitoring/open_activity_monitor_sql_server_management_s.md>)
- [Activity Monitor](<../../07_Monitoring_and_Troubleshooting/Performance_Monitoring/activity_monitor.md>)
- [Monitor performance by using the Query Store](<../Query_Store/monitoring_performance_by_using_the_query_sto/_index.md>)
- [sys.dm_exec_query_statistics_xml (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-query-statistics-xml-transact-sql)
- [sys.dm_exec_query_profiles (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-query-profiles-transact-sql)
- [Logical and physical showplan operator reference](<showplan_logical_and_physical_operators_refer/_index.md>)
- [Query Profiling Infrastructure](<query_profiling_infrastructure/_index.md>)
