---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/27_Parallel_query_processing"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Parallel query processing

[← Execution plan caching and reuse - Local variables and cardinality estimates](<26_Execution_plan_caching_and_reuse_L.md>) · [Parallel query processing - Degree of parallelism (DOP) →](<28_Parallel_query_processing_Degree_o.md>) · section 27/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 27/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Database Engine provides parallel queries to optimize query execution and index operations for computers that have more than one microprocessor (CPU). Because the Database Engine can perform a query or index operation in parallel by using several operating system worker threads, the operation finishes quickly and efficiently.

During query optimization, the Database Engine looks for queries or index operations that might benefit from parallel execution. For these queries, the Database Engine inserts exchange operators into the query execution plan to prepare the query for parallel execution. An exchange operator is an operator in a query execution plan that provides process management, data redistribution, and flow control. The exchange operator includes the `Distribute Streams`, `Repartition Streams`, and `Gather Streams` logical operators as subtypes, one or more of which can appear in the Showplan output of a query plan for a parallel query.

> **Important**
> Certain constructs inhibit the Database Engine's ability to use parallelism on the entire execution plan, or parts of the execution plan.

Constructs that inhibit parallelism include:

| Construct | Description |
| --- | --- |
| **Scalar UDFs** | For more information about scalar user-defined functions, see [Create User-defined Functions](https://learn.microsoft.com/en-us/sql/relational-databases/user-defined-functions/create-user-defined-functions-database-engine#Scalar). Starting with SQL Server 2019 (15.x), the SQL Server Database Engine can inline these functions, and unlock use of parallelism during query processing. For more information about scalar UDF inlining, see [Intelligent query processing in SQL databases](<../../Intelligent_Query_Processing/intelligent_query_processing_details/02_Scalar_UDF_inlining.md#scalar-udf-inlining>). |
| **Remote Query** | For more information about Remote Query, see [Logical and physical showplan operator reference](<../../Execution_Plans/showplan_logical_and_physical_operators_refer/_index.md>). |
| **Dynamic cursors** | For more information about cursors, see [DECLARE CURSOR](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/declare-cursor-transact-sql). |
| **Recursive queries** | For more information about recursion, see [Guidelines for Defining and Using Recursive Common Table Expressions](https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql#guidelines-for-defining-and-using-recursive-common-table-expressions) and [Recursion in T-SQL](https://learn.microsoft.com/en-us/previous-versions/sql/legacy/aa175801(v=sql.80)). |
| **Multi-statement table-valued functions (MSTVFs)** | For more information about MSTVFs, see [Create User-defined Functions (Database Engine)](https://learn.microsoft.com/en-us/sql/relational-databases/user-defined-functions/create-user-defined-functions-database-engine#TVF). |
| **`TOP` keyword** | For more information, see [TOP](https://learn.microsoft.com/en-us/sql/t-sql/queries/top-transact-sql). |

A query execution plan can contain the **NonParallelPlanReason** attribute in the **QueryPlan** element, which describes why parallelism wasn't used. Values for this attribute include:

| NonParallelPlanReason Value | Description |
| --- | --- |
| `MaxDOPSetToOne` | Maximum degree of parallelism set to `1`. |
| `EstimatedDOPIsOne` | Estimated degree of parallelism is `1`. |
| `NoParallelWithRemoteQuery` | Parallelism isn't supported for remote queries. |
| `NoParallelDynamicCursor` | Parallel plans not supported for dynamic cursors. |
| `NoParallelFastForwardCursor` | Parallel plans not supported for fast forward cursors. |
| `NoParallelCursorFetchByBookmark` | Parallel plans not supported for cursors that fetch by bookmark. |
| `NoParallelCreateIndexInNonEnterpriseEdition` | Parallel index creation not supported for non-Enterprise edition. |
| `NoParallelPlansInDesktopOrExpressEdition` | Parallel plans not supported for Desktop and Express edition. |
| `NonParallelizableIntrinsicFunction` | Query is referencing a non-parallelizable intrinsic function. |
| `CLRUserDefinedFunctionRequiresDataAccess` | Parallelism not supported for a CLR UDF that requires data access. |
| `TSQLUserDefinedFunctionsNotParallelizable` | Query is referencing a T-SQL User Defined Function that wasn't parallelizable. |
| `TableVariableTransactionsDoNotSupportParallelNestedTransaction` | Table variable transactions don't support parallel nested transactions. |
| `DMLQueryReturnsOutputToClient` | DML query returns output to client and isn't parallelizable. |
| `MixedSerialAndParallelOnlineIndexBuildNotSupported` | Unsupported mix of serial and parallel plans for a single online index build. |
| `CouldNotGenerateValidParallelPlan` | Verifying parallel plan failed, failing back to serial. |
| `NoParallelForMemoryOptimizedTables` | Parallelism not supported for referenced In-Memory OLTP tables. |
| `NoParallelForDmlOnMemoryOptimizedTable` | Parallelism not supported for DML on an In-Memory OLTP table. |
| `NoParallelForNativelyCompiledModule` | Parallelism not supported for referenced natively compiled modules. |
| `NoRangesResumableCreate` | Range generation failed for a resumable create operation. |

After exchange operators are inserted, the result is a parallel-query execution plan. A parallel-query execution plan can use more than one worker thread. A serial execution plan, used by a non-parallel (serial) query, uses only one worker thread for its execution. The actual number of worker threads used by a parallel query is determined at query plan execution initialization and depends on the complexity of the plan and the degree of parallelism.

Degree of parallelism (DOP) specifies the maximum number of processors that can be used to execute a parallel task. DOP doesn't indicate the total number of worker threads used by a query. The DOP limit is set per [task](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-os-tasks-transact-sql). It isn't a per [request](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-requests-transact-sql) or per query limit. This means that during a parallel query execution, a single request can spawn multiple tasks that are assigned to a [scheduler](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-os-tasks-transact-sql). More processors than specified by the `MAXDOP` might be used concurrently at any given point of query execution, when different tasks are executed concurrently. For more information, see the [Thread and task architecture guide](<../../../01_Architecture_and_Storage/Engine_Architecture/thread_and_task_architecture_guide/_index.md>).

The Query Optimizer doesn't use a parallel execution plan for a query if any one of the following conditions is true:

- The serial execution plan is trivial, or doesn't exceed the cost threshold for parallelism setting.

- The serial execution plan has a lower total estimated subtree cost than any parallel execution plan explored by the optimizer.

- The query contains scalar or relational operators that can't be run in parallel. Certain operators can cause a section of the query plan to run in serial mode, or the whole plan to run in serial mode.

> **Note**
> The total estimated subtree cost of a parallel plan can be lower than the cost threshold for parallelism setting. In other words, the total estimated subtree cost of the serial plan exceeded it, and the query plan with the lower total estimated subtree cost was chosen.
