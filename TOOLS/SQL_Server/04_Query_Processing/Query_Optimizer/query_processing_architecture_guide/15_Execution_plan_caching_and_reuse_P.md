---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/15_Execution_plan_caching_and_reuse_P"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Execution plan caching and reuse - Plan cache stores

[← Execution plan caching and reuse](<14_Execution_plan_caching_and_reuse.md>) · [Execution plan caching and reuse - Execution plan components →](<16_Execution_plan_caching_and_reuse_E.md>) · section 15/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The plan cache has two stores for all compiled plans:

- The **Object Plans** cache store (OBJCP), for plans related to persisted objects, such as stored procedures, functions, and triggers.
- The **SQL Plans** cache store (SQLCP), for plans related to autoparameterized, dynamic, or prepared queries.

The following query provides information about memory usage for these two cache stores:

```sql
SELECT *
FROM sys.dm_os_memory_clerks
WHERE name LIKE '%plans%';
```

The plan cache has two additional stores that don't store plans:

- The **Bound Trees** cache store (PHDR), for data structures used during plan compilation for views, constraints, and defaults. These structures are known as *bound trees* or *algebrizer trees*.
- The **Extended Stored Procedures** cache store (XPROC), for predefined system procedures, like [sp_executesql](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-executesql-transact-sql) or [xp_cmdshell](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/xp-cmdshell-transact-sql). These stored procedures use a DLL instead of T-SQL statements. The cached structure contains only the function name and the DLL name where the procedure is implemented.
