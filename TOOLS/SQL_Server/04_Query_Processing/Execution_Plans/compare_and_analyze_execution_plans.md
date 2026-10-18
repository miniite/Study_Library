---
id: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/compare_and_analyze_execution_plans"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/compare-and-analyze-execution-plans"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compare and Analyze Execution Plans

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/compare-and-analyze-execution-plans)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to compare and analyze execution plans by using SQL Server Management Studio. Execution plans display data retrieval methods of the Query Optimizer.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/compare-and-analyze-execution-plans](https://learn.microsoft.com/en-us/sql/relational-databases/performance/compare-and-analyze-execution-plans); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
This section explains how to compare and analyze execution plans by using Microsoft SQL Server Management Studio. This feature is available starting with SQL Server Management Studio v17.4.  
  
Execution plans graphically display the data retrieval methods chosen by the SQL Server Query Optimizer. Execution plans represent the execution cost of specific statements and queries in SQL Server using icons rather than the tabular representation produced by the [SET SHOWPLAN_ALL](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-showplan-all-transact-sql) or [SET SHOWPLAN_TEXT](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-showplan-text-transact-sql) statements. This graphical approach is very useful for understanding the performance characteristics of a query. 

SQL Server Management Studio includes functionality that allows users compare two execution plans, for example between perceived good and bad plans for the same query, and perform root cause analysis. Also included is the functionality to perform single query plan analysis, allowing insights into scenarios that may be affecting the performance of a query through analysis of its execution plan.

For more information on query execution plans, see [estimated execution plan](<display_the_estimated_execution_plan.md>), [actual execution plan](<display_an_actual_execution_plan.md>), and the [Query Processing Architecture Guide](<../Query_Optimizer/query_processing_architecture_guide/_index.md>).
  
## In This Section  
[Compare Execution Plans](<display_the_estimated_execution_plan.md>)     
[Analyze an Actual Execution Plan](<display_an_actual_execution_plan.md>)
