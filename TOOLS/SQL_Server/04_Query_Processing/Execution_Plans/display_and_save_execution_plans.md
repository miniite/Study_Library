---
id: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/display_and_save_execution_plans"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/display-and-save-execution-plans"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Display and save execution plans

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/display-and-save-execution-plans)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to display execution plans and how to save execution plans to a file in XML format by using SQL Server Management Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/display-and-save-execution-plans](https://learn.microsoft.com/en-us/sql/relational-databases/performance/display-and-save-execution-plans); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This section explains how to display execution plans and how to save execution plans to a file in XML format by using SQL Server Management Studio (SSMS).

Execution plans graphically display the data retrieval methods chosen by the SQL Server Query Optimizer. Execution plans represent the execution cost of specific statements and queries in SQL Server using icons rather than the tabular representation produced by the [SET SHOWPLAN_ALL](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-showplan-all-transact-sql) or [SET SHOWPLAN_TEXT](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-showplan-text-transact-sql) statements. This graphical approach is useful for understanding the performance characteristics of a query.

While the SQL Server Query Optimizer produces only one execution plan, there's the concept of *estimated* execution plan, an *actual* execution plan, and *live query statistics*.

- An [estimated execution plan](<display_the_estimated_execution_plan.md>) returns the compiled plan as produced by the Query Optimizer, based on estimations. This is the query plan that is stored in the plan cache. Producing the estimated execution plan doesn't actually execute the query or batch, and therefore doesn't contain any runtime information, such as actual resource usage metrics or runtime warnings.

- An [actual execution plan](<display_an_actual_execution_plan.md>) returns the compiled plan plus its [execution context](<../Query_Optimizer/query_processing_architecture_guide/14_Execution_plan_caching_and_reuse.md#execution-plan-caching-and-reuse>). It becomes available after the query execution has completed. This plan includes actual runtime information such as execution warnings, and in newer versions of the Database Engine, the elapsed and CPU time used during execution.

- [Live query statistics](<live_query_statistics.md>) return the compiled plan plus its execution context. This plan is available for in-flight query executions, and is updated every second. This includes runtime information such as the actual number of rows flowing through the [operators](<showplan_logical_and_physical_operators_refer/_index.md>), elapsed time, and the estimated query progress.

For more information on query execution plans, see the [Query processing architecture guide](<../Query_Optimizer/query_processing_architecture_guide/_index.md>).

## Related content

- [Display the Estimated Execution Plan](<display_the_estimated_execution_plan.md>)
- [Display an actual execution plan](<display_an_actual_execution_plan.md>)
- [Save an Execution Plan in XML Format](<save_an_execution_plan_in_xml_format.md>)
