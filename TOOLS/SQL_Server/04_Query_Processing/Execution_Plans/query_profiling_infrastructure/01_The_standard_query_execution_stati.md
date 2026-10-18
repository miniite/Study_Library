---
id: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/query_profiling_infrastructure/01_The_standard_query_execution_stati"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-profiling-infrastructure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Profiling Infrastructure - The standard query execution statistics profiling infrastructure

[← overview](<_index.md>) · [The lightweight query execution statistics profiling infrastructure →](<02_The_lightweight_query_execution_st.md>) · section 1/5 of [Query Profiling Infrastructure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how the SQL Server Database Engine accesses runtime information on query execution plans to understand the workload and how resource usage is driven.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-profiling-infrastructure](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-profiling-infrastructure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The *query execution statistics profile infrastructure*, or standard profiling, must be enabled to collect information about execution plans, namely row count, CPU, and I/O usage. The following methods of collecting execution plan information for a **target session** use the standard profiling infrastructure:

- [SET STATISTICS XML](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-statistics-xml-transact-sql)
- [SET STATISTICS PROFILE](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-statistics-profile-transact-sql)
- [Live Query Statistics](<../live_query_statistics.md>)

> **Note**
> Selecting the button **Include Live Query Statistics** in SQL Server Management Studio uses the standard profiling infrastructure. In later versions of SQL Server, if the [lightweight profiling infrastructure](#lwp) is enabled, then it's used by live query statistics instead of standard profiling when viewed through [Activity Monitor](<../../../07_Monitoring_and_Troubleshooting/Performance_Monitoring/activity_monitor.md>) or directly querying the [sys.dm_exec_query_profiles](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-query-profiles-transact-sql) DMV.

The following methods of collecting execution plan information globally for **all sessions** use the standard profiling infrastructure:

- The `query_post_execution_showplan` extended event. To enable Extended Events, see [Monitor System Activity Using Extended Events](<../../../07_Monitoring_and_Troubleshooting/Extended_Events/monitor_system_activity_using_extended_events.md>).
- The **Showplan XML** trace event in [SQL Trace](https://learn.microsoft.com/en-us/sql/relational-databases/sql-trace/sql-trace) and [SQL Server Profiler](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/sql-server-profiler). For more information on this trace event, see [Showplan XML Event Class](https://learn.microsoft.com/en-us/sql/relational-databases/event-classes/showplan-xml-event-class).

When running an extended event session that uses the `query_post_execution_showplan` event, then the [sys.dm_exec_query_profiles](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-query-profiles-transact-sql) DMV is also populated, which enables live query statistics for all sessions, using [Activity Monitor](<../../../07_Monitoring_and_Troubleshooting/Performance_Monitoring/activity_monitor.md>) or directly querying the DMV. For more information, see [Live Query Statistics](<../live_query_statistics.md>).

<a id="lwp"></a>
