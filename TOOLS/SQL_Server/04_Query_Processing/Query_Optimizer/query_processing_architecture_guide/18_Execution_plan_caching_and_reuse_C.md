---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/18_Execution_plan_caching_and_reuse_C"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Execution plan caching and reuse - Cache multiple plans for the same query

[← Execution plan caching and reuse - Reuse plans for identical statements](<17_Execution_plan_caching_and_reuse_R.md>) · [Execution plan caching and reuse - Remove execution plans from the plan cache →](<19_Execution_plan_caching_and_reuse_R.md>) · section 18/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Queries and execution plans are uniquely identifiable in the Database Engine, much like a fingerprint:

- The *query plan hash* is a binary hash value calculated on the execution plan for a given query, and used to uniquely identify similar execution plans.
- The *query hash* is a binary hash value calculated on the T-SQL text of a query, and is used to uniquely identify queries.

You can retrieve a compiled plan from the plan cache by using a *plan handle*. This transient identifier stays constant only while the plan stays in the cache. The plan handle is a hash value derived from the compiled plan of the entire batch. The plan handle for a compiled plan stays the same even if one or more statements in the batch get recompiled.

> **Note**
> If you compile a plan for a batch instead of a single statement, you can use the plan handle and statement offsets to get the plan for individual statements in the batch.
> The `sys.dm_exec_requests` DMV contains the `statement_start_offset` and `statement_end_offset` columns for each record. These columns refer to the currently executing statement of a currently executing batch or persisted object. For more information, see [sys.dm_exec_requests](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-requests-transact-sql).
> The `sys.dm_exec_query_stats` DMV also contains these columns for each record. These columns refer to the position of a statement within a batch or persisted object. For more information, see [sys.dm_exec_query_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-query-stats-transact-sql).

The actual T-SQL text of a batch is stored in a separate memory space from the plan cache, called the *SQL Manager* cache (SQLMGR). You can retrieve the T-SQL text for a compiled plan from the SQL Manager cache by using a *SQL handle*. This transient identifier remains constant only while at least one plan that references it remains in the plan cache. The SQL handle is a hash value derived from the entire batch text, and is guaranteed to be unique for every batch.

> **Note**
> Like a compiled plan, the T-SQL text is stored per batch, including the comments. The SQL handle contains the MD5 hash of the entire batch text and is guaranteed to be unique for every batch.

The following query provides information about memory usage for the SQL Manager cache:

```sql
SELECT *
FROM sys.dm_os_memory_objects
WHERE type = 'MEMOBJ_SQLMGR';
```

There's a one-to-many relationship between a SQL handle and plan handles. This condition occurs when the cache key for the compiled plans is different. This difference might occur due to change in `SET` options between two executions of the same batch.

Consider the following stored procedure:

```sql
USE WideWorldImporters;
GO

CREATE PROCEDURE usp_SalesByCustomer
(
    @CID INT
)
AS
SELECT *
FROM Sales.Customers
WHERE CustomerID = @CID;
GO

SET ANSI_DEFAULTS ON;
GO

EXECUTE usp_SalesByCustomer 10;
GO
```

Verify what you can find in the plan cache by using the following query:

```sql
SELECT cp.memory_object_address,
       cp.objtype,
       refcounts,
       usecounts,
       qs.query_plan_hash,
       qs.query_hash,
       qs.plan_handle,
       qs.sql_handle
FROM sys.dm_exec_cached_plans AS cp
CROSS APPLY sys.dm_exec_sql_text(cp.plan_handle)
CROSS APPLY sys.dm_exec_query_plan(cp.plan_handle)
     INNER JOIN sys.dm_exec_query_stats AS qs
         ON qs.plan_handle = cp.plan_handle
WHERE text LIKE '%usp_SalesByCustomer%';
GO
```

Here's the result set.

```output
memory_object_address    objtype   refcounts   usecounts   query_plan_hash    query_hash
---------------------   -------  ---------  ---------  ------------------ ------------------
0x000001CC6C534060        Proc      2           1           0x3B4303441A1D7E6D 0xA05D5197DA1EAC2D

plan_handle
------------------------------------------------------------------------------------------
0x0500130095555D02D022F111CD01000001000000000000000000000000000000000000000000000000000000

sql_handle
------------------------------------------------------------------------------------------
0x0300130095555D02C864C10061AB000001000000000000000000000000000000000000000000000000000000
```

Now execute the stored procedure with a different parameter, with no other changes to execution context:

```sql
EXECUTE usp_SalesByCustomer 8;
GO
```

Verify again what you can find in the plan cache. Here's the result set.

```output
memory_object_address    objtype   refcounts   usecounts   query_plan_hash    query_hash
---------------------   -------  ---------  ---------  ------------------ ------------------
0x000001CC6C534060        Proc      2           2           0x3B4303441A1D7E6D 0xA05D5197DA1EAC2D

plan_handle
------------------------------------------------------------------------------------------
0x0500130095555D02D022F111CD01000001000000000000000000000000000000000000000000000000000000

sql_handle
------------------------------------------------------------------------------------------
0x0300130095555D02C864C10061AB000001000000000000000000000000000000000000000000000000000000
```

Notice the `usecounts` value increases to `2`, which means the same cached plan is reused as-is, because the execution context data structures are reused. Now change the `SET ANSI_DEFAULTS` option and execute the stored procedure by using the same parameter.

```sql
SET ANSI_DEFAULTS OFF;
GO

EXECUTE usp_SalesByCustomer 8;
GO
```

Verify again what you can find in the plan cache. Here's the result set.

```output
memory_object_address    objtype   refcounts   usecounts   query_plan_hash    query_hash
---------------------   -------  ---------  ---------  ------------------ ------------------
0x000001CD01DEC060        Proc      2           1           0x3B4303441A1D7E6D 0xA05D5197DA1EAC2D
0x000001CC6C534060        Proc      2           2           0x3B4303441A1D7E6D 0xA05D5197DA1EAC2D

plan_handle
------------------------------------------------------------------------------------------
0x0500130095555D02B031F111CD01000001000000000000000000000000000000000000000000000000000000
0x0500130095555D02D022F111CD01000001000000000000000000000000000000000000000000000000000000

sql_handle
------------------------------------------------------------------------------------------
0x0300130095555D02C864C10061AB000001000000000000000000000000000000000000000000000000000000
0x0300130095555D02C864C10061AB000001000000000000000000000000000000000000000000000000000000
```

Notice there are now two entries in the `sys.dm_exec_cached_plans` DMV output:

- The `usecounts` column shows the value `1` in the first record. This value represents the plan executed once with `SET ANSI_DEFAULTS OFF`.
- The `usecounts` column shows the value `2` in the second record. This value represents the plan executed with `SET ANSI_DEFAULTS ON`, because it was executed twice.
- The different `memory_object_address` refers to a different execution plan entry in the plan cache. However, the `sql_handle` value is the same for both entries because they refer to the same batch.
  - The execution with `ANSI_DEFAULTS` set to `OFF` has a new `plan_handle`, and it's available for reuse for calls that have the same set of `SET` options. The new plan handle is necessary because the execution context was reinitialized due to changed `SET` options. But that change doesn't trigger a recompile: both entries refer to the same plan and query, as evidenced by the same `query_plan_hash` and `query_hash` values.

This situation means that you have two plan entries in the cache corresponding to the same batch. It underscores the importance of making sure that the plan cache affecting `SET` options are the same when the same queries are executed repeatedly. This approach optimizes plan reuse and keeps the plan cache size to its required minimum.

> **Tip**
> A common pitfall is that different clients can have different default values for the `SET` options. For example, a connection made through SQL Server Management Studio automatically sets `QUOTED_IDENTIFIER` to `ON`, while SQLCMD sets `QUOTED_IDENTIFIER` to `OFF`. Executing the same queries from these two clients results in multiple plans (as described in the previous example).
