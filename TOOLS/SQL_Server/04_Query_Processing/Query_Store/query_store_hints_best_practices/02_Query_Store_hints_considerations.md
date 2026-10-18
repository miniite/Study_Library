---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_hints_best_practices/02_Query_Store_hints_considerations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints-best-practices"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store hints best practices - Query Store hints considerations

[← Use cases for Query Store hints](<01_Use_cases_for_Query_Store_hints.md>) · [overview ↑](<_index.md>) · section 2/2 of [Query Store hints best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Best practices for the Query Store hints feature, which helps you to shape query plans without changing application code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints-best-practices](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Consider the following scenarios when deploying Query Store hints.

### Data distribution changes

Plan guides, forced plans via the Query Store, and Query Store hints override the optimizer's decision making. The Query Store hint might be beneficial now, but not in the future. For example, if a Query Store hint helps a query in previous data distribution, it might be counter-productive if large-scale DML operations change the data. A new data distribution might cause the optimizer to make a better decision than the hint. This scenario is the most common consequence of forcing plan behavior.

### Regularly reevaluate your Query Store hints strategy

Reevaluate your existing Query Store hints strategy in the following cases:

- After known large data distribution changes.
- When the resources available to the database change. For example, when the compute size of your Azure SQL Database, SQL Managed Instance, or SQL Server virtual machine changes.
- Where plan fixing has become long-lived. Query Store hints are best used for short-term fixes.
- Unexpected performance regressions.

### Broad impact potential

Query Store hints affect all executions of the query, regardless of parameter set, source application, user, or result set. In the case of accidentally performance regression, Query Store hints created with [sys.sp_query_store_set_hints](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-query-store-set-hints-transact-sql) can be easily removed with [sys.sp_query_store_clear_hints](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-query-store-clear-hints-transact-sql).

Carefully load test changes for mission critical or sensitive systems before applying Query Store hints in production.

### Forced parameterization and the RECOMPILE hint are not supported

Applying the `RECOMPILE` query hint with Query Store hints isn't supported when the database option [PARAMETERIZATION is set to FORCED](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#parameterization_option-). For more information, see [Guidelines for Using Forced Parameterization](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>).

The `RECOMPILE` hint isn't compatible with forced parameterization set at the database level. If the database uses forced parameterization, and the `RECOMPILE` hint is part of the hints string set in Query Store for a query, the Database Engine ignores the `RECOMPILE` hint and applies other hints if specified. Additionally, starting in July 2022 in Azure SQL Database, a warning (error code 12461) is issued stating that the `RECOMPILE` hint was ignored.

For information on which query hints can be applied, see [Supported query hints](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-query-store-set-hints-transact-sql#supported-query-hints).

## Related content

- [Save an Execution Plan in XML Format](<../../Execution_Plans/save_an_execution_plan_in_xml_format.md>)
- [Display and save execution plans](<../../Execution_Plans/display_and_save_execution_plans.md>)
- [Configure the max degree of parallelism (MAXDOP) in Azure SQL Database and SQL database in Fabric](https://learn.microsoft.com/en-us/azure/azure-sql/database/configure-max-degree-of-parallelism)
