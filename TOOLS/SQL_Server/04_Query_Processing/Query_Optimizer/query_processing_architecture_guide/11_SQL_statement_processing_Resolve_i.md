---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/11_SQL_statement_processing_Resolve_i"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - SQL statement processing - Resolve indexes on views

[← SQL statement processing - Use hints with views](<10_SQL_statement_processing_Use_hints.md>) · [SQL statement processing - Resolve distributed partitioned views →](<12_SQL_statement_processing_Resolve_d.md>) · section 11/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As with any index, the Database Engine chooses to use an indexed view in its query plan only if the Query Optimizer determines it's beneficial to do so.

You can create indexed views in any edition of the Database Engine. In some editions, the Query Optimizer automatically considers the indexed view, while in other editions you need to use the `NOEXPAND` table hint. Automatic use of an indexed view by the Query Optimizer is [supported only in specific editions](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025#manageability) of SQL Server.

> **Note**
> Azure SQL Database and Azure SQL Managed Instance support automatic use of indexed views without specifying the `NOEXPAND` hint.

The Query Optimizer uses an indexed view when the following conditions are met:

- These session options are set to `ON`:
  - `ANSI_NULLS`
  - `ANSI_PADDING`
  - `ANSI_WARNINGS`
  - `ARITHABORT`
  - `CONCAT_NULL_YIELDS_NULL`
  - `QUOTED_IDENTIFIER`
- The `NUMERIC_ROUNDABORT` session option is set to `OFF`.
- The Query Optimizer finds a match between the view index columns and elements in the query, such as:
  - Search condition predicates in the `WHERE` clause
  - Join operations
  - Aggregate functions
  - `GROUP BY` clauses
  - Table references
- The estimated cost for using the index has the lowest cost of any access mechanisms considered by the Query Optimizer.
- Every table referenced in the query (either directly, or by expanding a view to access its underlying tables) that corresponds to a table reference in the indexed view must have the same set of hints applied on it in the query.

> **Note**
> The `READCOMMITTED` and `READCOMMITTEDLOCK` hints are always considered different hints in this context, regardless of the current transaction isolation level.

Other than the requirements for the `SET` options and table hints, these are the same rules that the Query Optimizer uses to determine whether a table index covers a query. You don't need to specify anything else in the query for an indexed view to be used.

A query doesn't have to explicitly reference an indexed view in the `FROM` clause for the Query Optimizer to use the indexed view. If the query contains references to columns in the base tables that are also present in the indexed view, and the Query Optimizer estimates that using the indexed view provides the lowest cost access mechanism, the Query Optimizer chooses the indexed view, similar to the way it chooses base table indexes when they aren't directly referenced in a query. The Query Optimizer can choose the view when it contains columns that aren't referenced by the query, as long as the view offers the lowest cost option for covering one or more of the columns specified in the query.

The Query Optimizer treats an indexed view referenced in the `FROM` clause as a standard view. The Query Optimizer expands the definition of the view into the query at the start of the optimization process. Then, indexed view matching is performed. The indexed view can be used in the final execution plan selected by the Query Optimizer, or instead, the plan might materialize necessary data from the view by accessing the base tables referenced by the view. The Query Optimizer chooses the lowest-cost alternative.

#### Use hints with indexed views

You can prevent view indexes from being used for a query by using the `EXPAND VIEWS` query hint, or you can use the `NOEXPAND` table hint to force the use of an index for an indexed view specified in the `FROM` clause of a query. However, you should let the Query Optimizer dynamically determine the best access methods to use for each query. Limit your use of `EXPAND` and `NOEXPAND` to specific cases where testing has shown that they improve performance significantly.

- The `EXPAND VIEWS` option specifies that the Query Optimizer not use any view indexes for the whole query.

- When you specify `NOEXPAND` for a view, the Query Optimizer considers using any indexes defined on the view. `NOEXPAND` specified with the optional `INDEX()` clause forces the Query Optimizer to use the specified indexes. You can specify `NOEXPAND` only for an indexed view and can't specify it for a view that isn't indexed. Automatic use of an indexed view by the Query Optimizer is supported only in specific editions of SQL Server.

  > **Note**
  > Azure SQL Database and Azure SQL Managed Instance support automatic use of indexed views without specifying the `NOEXPAND` hint.

When neither `NOEXPAND` nor `EXPAND VIEWS` is specified in a query that contains a view, the view is expanded to access underlying tables. If the query that makes up the view contains any table hints, these hints are propagated to the underlying tables. (This process is explained in more detail in [View resolution](#view-resolution).) As long as the set of hints that exists on the underlying tables of the view are identical to each other, the query is eligible to be matched with an indexed view. Most of the time, these hints match each other, because they're inherited directly from the view. However, if the query references tables instead of views, and the hints applied directly on these tables aren't identical, then such a query isn't eligible for matching with an indexed view. If the `INDEX`, `PAGLOCK`, `ROWLOCK`, `TABLOCKX`, `UPDLOCK`, or `XLOCK` hints apply to the tables referenced in the query after view expansion, the query isn't eligible for indexed view matching.

If a table hint in the form of `INDEX ( index_val [ ,...n] )` references a view in a query and you don't also specify the `NOEXPAND` hint, the index hint is ignored. To specify use of a particular index, use `NOEXPAND`.

Generally, when the Query Optimizer matches an indexed view to a query, it applies any hints specified on the tables or views in the query directly to the indexed view. If the Query Optimizer chooses not to use an indexed view, it propagates any hints directly to the tables referenced in the view. For more information, see [View resolution](#view-resolution). This propagation doesn't apply to join hints. They are applied only in their original position in the query. The Query Optimizer doesn't consider join hints when matching queries to indexed views. If a query plan uses an indexed view that matches part of a query that contains a join hint, the join hint isn't used in the plan.

Hints aren't allowed in the definitions of indexed views. The Database Engine ignores hints inside indexed view definitions when maintaining them, or when executing queries that use indexed views.

For more information, see [Table Hints](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-table#using-noexpand).
