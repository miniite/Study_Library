---
id: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/query_profiling_infrastructure/04_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-profiling-infrastructure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Profiling Infrastructure - Remarks

[← Query Profiling Infrastructure usage guidance](<03_Query_Profiling_Infrastructure_usa.md>) · [Related content →](<05_Related_content.md>) · section 4/5 of [Query Profiling Infrastructure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how the SQL Server Database Engine accesses runtime information on query execution plans to understand the workload and how resource usage is driven.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-profiling-infrastructure](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-profiling-infrastructure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> Due to a possible random access violation while executing a monitoring stored procedure that references [sys.dm_exec_query_statistics_xml](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-query-statistics-xml-transact-sql), ensure [KB 4078596](https://support.microsoft.com/help/4078596) is installed in SQL Server 2016 (13.x) and SQL Server 2017 (14.x).

Starting with lightweight profiling v2 and its low overhead, any server that isn't already CPU bound can run lightweight profiling **continuously**, and allow database professionals to tap into any running execution at any time, for example using Activity Monitor or directly querying `sys.dm_exec_query_profiles`, and get the query plan with runtime statistics.

For more information on the performance overhead of query profiling, see the blog post [Developers Choice: Query progress - anytime, anywhere](https://techcommunity.microsoft.com/blog/sqlserver/developers-choice-query-progress---anytime-anywhere/385004).

Extended Events that use lightweight profiling use information from standard profiling, in case the standard profiling infrastructure is already enabled. For example, an extended event session using `query_post_execution_showplan` is running, and another session using `query_post_execution_plan_profile` is started. The second session still uses information from standard profiling.

> **Note**
> On SQL Server 2017 (14.x), Lightweight Profiling is off by default but is activated when an Extended Event trace relying on `query_post_execution_plan_profile` is started, and is then deactivated again when the trace is stopped. As a consequence, if Extended Event traces based on `query_post_execution_plan_profile` are frequently started and stopped on a SQL Server 2017 (14.x) instance, you should activate Lightweight Profiling at global level with trace flag 7412 to avoid the repeated activation/deactivation overhead.
