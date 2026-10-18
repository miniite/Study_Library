---
id: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/query_profiling_infrastructure"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-profiling-infrastructure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Profiling Infrastructure

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-profiling-infrastructure)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how the SQL Server Database Engine accesses runtime information on query execution plans to understand the workload and how resource usage is driven.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-profiling-infrastructure](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-profiling-infrastructure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The SQL Server Database Engine provides access to runtime information on query execution plans. One of the most important actions when a performance issue occurs, is to get precise understanding on the workload that is executing and how resource usage is being driven. Thus, access to the [actual execution plan](<../display_an_actual_execution_plan.md>) is important.

While query completion is a prerequisite for the availability of an actual query plan, [live query statistics](<../live_query_statistics.md>) can provide real-time insights into the query execution process as the data flows from one [query plan operator](<../showplan_logical_and_physical_operators_refer/_index.md>) to another. The live query plan displays the overall query progress and operator-level run-time execution statistics such as the number of rows produced, elapsed time, operator progress, etc. Because this data is available in real time without needing to wait for the query to complete, these execution statistics are extremely useful for debugging query performance issues, such as long running queries, and queries that run indefinitely and never finish.

## Sections (read in order)

1. [The standard query execution statistics profiling infrastructure](<01_The_standard_query_execution_stati.md>)
2. [The lightweight query execution statistics profiling infrastructure](<02_The_lightweight_query_execution_st.md>)
3. [Query Profiling Infrastructure usage guidance](<03_Query_Profiling_Infrastructure_usa.md>)
4. [Remarks](<04_Remarks.md>)
5. [Related content](<05_Related_content.md>)
