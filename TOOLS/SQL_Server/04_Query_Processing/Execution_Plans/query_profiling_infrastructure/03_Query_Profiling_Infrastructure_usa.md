---
id: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/query_profiling_infrastructure/03_Query_Profiling_Infrastructure_usa"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-profiling-infrastructure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Profiling Infrastructure - Query Profiling Infrastructure usage guidance

[← The lightweight query execution statistics profiling infrastructure](<02_The_lightweight_query_execution_st.md>) · [Remarks →](<04_Remarks.md>) · section 3/5 of [Query Profiling Infrastructure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how the SQL Server Database Engine accesses runtime information on query execution plans to understand the workload and how resource usage is driven.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-profiling-infrastructure](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-profiling-infrastructure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table summarizes the actions to enable either standard profiling or lightweight profiling, both globally (at the server level) or in a single session. Also includes the earliest version for which the action is available.

| Scope | Standard Profiling | Lightweight Profiling |
| --- | --- | --- |
| Global | Extended Event session with the `query_post_execution_showplan` XE; Starting with SQL Server 2012 (11.x) | Trace flag 7412; Starting with SQL Server 2016 (13.x) SP1 |
| Global | SQL Trace and SQL Server Profiler with the `Showplan XML` trace event | Extended Event session with the `query_thread_profile` XE; Starting with SQL Server 2014 (12.x) SP2 |
| Global | N/A | Extended Event session with the `query_post_execution_plan_profile` XE; Starting with SQL Server 2017 (14.x) CU14 and SQL Server 2019 (15.x) |
| Session | Use `SET STATISTICS XML ON` | Use the `QUERY_PLAN_PROFILE` query hint together with an Extended Event session with the `query_plan_profile` XE; Starting with SQL Server 2016 (13.x) SP2 CU3 and SQL Server 2017 (14.x) CU11 |
| Session | Use `SET STATISTICS PROFILE ON` | N/A |
| Session | Select the [Live Query Statistics](<../live_query_statistics.md>) button in SSMS; Starting with SQL Server 2014 (12.x) SP2 | N/A |
