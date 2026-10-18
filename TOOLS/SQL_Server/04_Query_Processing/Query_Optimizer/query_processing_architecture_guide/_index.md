---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide

**Learn page, split into 37 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide)

<!-- explainer:start -->
> **From Microsoft Learn** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The SQL Server Database Engine processes queries on various data storage architectures such as local tables, partitioned tables, and tables distributed across multiple servers. The following sections cover how the Database Engine processes queries and optimizes query reuse through execution plan caching.

The code samples in this article use the `AdventureWorks2025`, `AdventureWorksDW2025`, or `AdventureWorksLT2025` sample database, which you can download from the [Azure Data SQL Samples Repository](https://github.com/microsoft/sql-server-samples) GitHub repository.

## Sections (read in order)

1. [Execution modes](<01_Execution_modes.md>)
2. [SQL statement processing](<02_SQL_statement_processing.md>)
3. [SQL statement processing - Logical operator precedence](<03_SQL_statement_processing_Logical_o.md>)
4. [SQL statement processing - Optimize SELECT statements](<04_SQL_statement_processing_Optimize.md>)
5. [SQL statement processing - Process a SELECT statement](<05_SQL_statement_processing_Process_a.md>)
6. [SQL statement processing - Constant folding and expression evaluation](<06_SQL_statement_processing_Constant.md>)
7. [SQL statement processing - Process other statements](<07_SQL_statement_processing_Process_o.md>)
8. [SQL statement processing - Worktables](<08_SQL_statement_processing_Worktable.md>)
9. [SQL statement processing - View resolution](<09_SQL_statement_processing_View_reso.md>)
10. [SQL statement processing - Use hints with views](<10_SQL_statement_processing_Use_hints.md>)
11. [SQL statement processing - Resolve indexes on views](<11_SQL_statement_processing_Resolve_i.md>)
12. [SQL statement processing - Resolve distributed partitioned views](<12_SQL_statement_processing_Resolve_d.md>)
13. [Stored procedure and trigger execution](<13_Stored_procedure_and_trigger_execu.md>)
14. [Execution plan caching and reuse](<14_Execution_plan_caching_and_reuse.md>)
15. [Execution plan caching and reuse - Plan cache stores](<15_Execution_plan_caching_and_reuse_P.md>)
16. [Execution plan caching and reuse - Execution plan components](<16_Execution_plan_caching_and_reuse_E.md>)
17. [Execution plan caching and reuse - Reuse plans for identical statements](<17_Execution_plan_caching_and_reuse_R.md>)
18. [Execution plan caching and reuse - Cache multiple plans for the same query](<18_Execution_plan_caching_and_reuse_C.md>)
19. [Execution plan caching and reuse - Remove execution plans from the plan cache](<19_Execution_plan_caching_and_reuse_R.md>)
20. [Execution plan caching and reuse - Recompile execution plans](<20_Execution_plan_caching_and_reuse_R.md>)
21. [Execution plan caching and reuse - Use explicit parameters for plan reuse](<21_Execution_plan_caching_and_reuse_U.md>)
22. [Execution plan caching and reuse - Simple parameterization](<22_Execution_plan_caching_and_reuse_S.md>)
23. [Execution plan caching and reuse - Forced parameterization](<23_Execution_plan_caching_and_reuse_F.md>)
24. [Execution plan caching and reuse - Prepare SQL statements](<24_Execution_plan_caching_and_reuse_P.md>)
25. [Execution plan caching and reuse - Parameter sensitivity](<25_Execution_plan_caching_and_reuse_P.md>)
26. [Execution plan caching and reuse - Local variables and cardinality estimates](<26_Execution_plan_caching_and_reuse_L.md>)
27. [Parallel query processing](<27_Parallel_query_processing.md>)
28. [Parallel query processing - Degree of parallelism (DOP)](<28_Parallel_query_processing_Degree_o.md>)
29. [Parallel query processing - Parallel query example](<29_Parallel_query_processing_Parallel.md>)
30. [Parallel query processing - Parallel index operations](<30_Parallel_query_processing_Parallel.md>)
31. [Distributed query architecture](<31_Distributed_query_architecture.md>)
32. [Query processing on partitioned tables and indexes](<32_Query_processing_on_partitioned_ta.md>)
33. [Query processing on partitioned tables and indexes - New partition-aware seek operation](<33_Query_processing_on_partitioned_ta.md>)
34. [Query processing on partitioned tables and indexes - Display partitioning information in query execution plans](<34_Query_processing_on_partitioned_ta.md>)
35. [Query processing on partitioned tables and indexes - Best practices](<35_Query_processing_on_partitioned_ta.md>)
36. [Query processing on partitioned tables and indexes - Example](<36_Query_processing_on_partitioned_ta.md>)
37. [Related content](<37_Related_content.md>)
