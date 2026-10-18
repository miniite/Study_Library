---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/23_Execution_plan_caching_and_reuse_F"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Execution plan caching and reuse - Forced parameterization

[← Execution plan caching and reuse - Simple parameterization](<22_Execution_plan_caching_and_reuse_S.md>) · [Execution plan caching and reuse - Prepare SQL statements →](<24_Execution_plan_caching_and_reuse_P.md>) · section 23/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 23/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can override the default simple parameterization behavior of the Database Engine by specifying that all `SELECT`, `INSERT`, `UPDATE`, and `DELETE` statements in a database be parameterized, subject to certain limitations. Enable forced parameterization by setting the `PARAMETERIZATION` option to `FORCED` in the `ALTER DATABASE` statement. Forced parameterization might improve the performance of certain databases by reducing the frequency of query compilations and recompilations. Databases that might benefit from forced parameterization are generally those that experience high volumes of concurrent queries from sources such as point-of-sale applications.

When you set the `PARAMETERIZATION` option to `FORCED`, any literal value that appears in a `SELECT`, `INSERT`, `UPDATE`, or `DELETE` statement, submitted in any form, is converted to a parameter during query compilation. The exceptions are literals that appear in the following query constructs:

- `INSERT...EXECUTE` statements.
- Statements inside the bodies of stored procedures, triggers, or user-defined functions. The Database Engine already reuses query plans for these routines.
- Prepared statements that are already parameterized on the client-side application.
- Statements that contain XQuery method calls, where the method appears in a context where its arguments would typically be parameterized, such as a `WHERE` clause. If the method appears in a context where its arguments wouldn't be parameterized, the rest of the statement is parameterized.
- Statements inside a T-SQL cursor. (`SELECT` statements inside API cursors are parameterized.)
- Deprecated query constructs.
- Any statement that runs in the context of `ANSI_PADDING` or `ANSI_NULLS` set to `OFF`.
- Statements that contain more than 2,097 literals that are eligible for parameterization.
- Statements that reference variables, such as `WHERE T.col2 >= @bb`.
- Statements that contain the `RECOMPILE` query hint.
- Statements that contain a `COMPUTE` clause.
- Statements that contain a `WHERE CURRENT OF` clause.

The following query clauses aren't parameterized. In these cases, only the clauses aren't parameterized. Other clauses within the same query can be eligible for forced parameterization.

- The `<select_list>` of any `SELECT` statement. This list includes `SELECT` lists of subqueries and `SELECT` lists inside `INSERT` statements.
- Subquery `SELECT` statements that appear inside an `IF` statement.
- The `TOP`, `TABLESAMPLE`, `HAVING`, `GROUP BY`, `ORDER BY`, `OUTPUT...INTO`, or `FOR XML` clauses of a query.
- Arguments, either direct or as subexpressions, to `OPENROWSET`, `OPENQUERY`, `OPENDATASOURCE`, `OPENXML`, or any `FULLTEXT` operator.
- The pattern and escape_character arguments of a `LIKE` clause.
- The style argument of a `CONVERT` clause.
- Integer constants inside an `IDENTITY` clause.
- Constants specified by using ODBC extension syntax.
- Constant-foldable expressions that are arguments of the `+`, `-`, `*`, `/`, and `%` operators. When considering eligibility for forced parameterization, the Database Engine considers an expression to be constant-foldable when either of the following conditions is true:
  - No columns, variables, or subqueries appear in the expression.
  - The expression contains a `CASE` clause.
- Arguments to query hint clauses, including the *number_of_rows* argument of the `FAST` query hint, the *number_of_processors* argument of the `MAXDOP` query hint, and the *number* argument of the `MAXRECURSION` query hint.

Parameterization occurs at the level of individual T-SQL statements. In other words, individual statements in a batch are parameterized. After compiling, a parameterized query executes in the context of the batch in which it was originally submitted. If an execution plan for a query is cached, you can determine whether the query was parameterized by referencing the `sql` column of the `sys.syscacheobjects` dynamic management view. If a query is parameterized, the names and data types of parameters come before the text of the submitted batch in this column, such as `(@1 TINYINT)`.

> **Note**
> Parameter names are arbitrary. Users or applications shouldn't rely on a particular naming order. Also, the following items can change between versions of SQL Server and cumulative update (CU) upgrades: Parameter names, the choice of literals that are parameterized, and the spacing in the parameterized text.

#### Data types of parameters

When the Database Engine parameterizes literals, the parameters are converted to the following data types:

- Integer literals whose size would otherwise fit within the **int** data type parameterize to **int**. Larger integer literals that are parts of predicates that involve any comparison operator (includes `<`, `<=`, `=`, `!=`, `>`, `>=`, `!<`, `!>`, `<>`, `ALL`, `ANY`, `SOME`, `BETWEEN`, and `IN`) parameterize to **numeric(38,0)**. Larger literals that aren't parts of predicates that involve comparison operators parameterize to **numeric** whose precision is just large enough to support its size and whose scale is 0.
- Fixed-point numeric literals that are parts of predicates that involve comparison operators parameterize to **numeric** whose precision is 38 and whose scale is just large enough to support its size. Fixed-point numeric literals that aren't parts of predicates that involve comparison operators parameterize to **numeric** whose precision and scale are just large enough to support its size.
- Floating point numeric literals parameterize to **float(53)**.
- Non-Unicode string literals parameterize to **varchar(8000)** if the literal fits within 8,000 characters, and to **varchar(max)** if it's larger than 8,000 characters.
- Unicode string literals parameterize to **nvarchar(4000)** if the literal fits within 4,000 Unicode characters, and to **nvarchar(max)** if the literal is larger than 4,000 characters.
- Binary literals parameterize to **varbinary(8000)** if the literal fits within 8,000 bytes. If it's larger than 8,000 bytes, it's converted to **varbinary(max)**.
- Money literals parameterize to **money**.

#### Guidelines for using forced parameterization

Consider the following points when you set the `PARAMETERIZATION` option to `FORCED`:

- Forced parameterization changes the literal constants in a query to parameters when compiling a query. Therefore, the Query Optimizer can choose suboptimal plans for queries. In particular, the Query Optimizer is less likely to match the query to an indexed view or an index on a computed column. It might also choose suboptimal plans for queries posed on partitioned tables and distributed partitioned views. Don't use forced parameterization for environments that rely heavily on indexed views and indexes on computed columns. Generally, only experienced database professionals should use the `PARAMETERIZATION FORCED` option after determining that it doesn't adversely affect performance.
- Distributed queries that reference more than one database are eligible for forced parameterization as long as the `PARAMETERIZATION` option is set to `FORCED` in the database whose context the query is running.
- Setting the `PARAMETERIZATION` option to `FORCED` flushes all query plans from the plan cache of a database, except those that are currently compiling, recompiling, or running. Plans for queries that are compiling or running during the setting change are parameterized the next time the query executes.
- Setting the `PARAMETERIZATION` option is an online operation that requires no database-level exclusive locks.
- The current setting of the `PARAMETERIZATION` option is preserved when reattaching or restoring a database.

You can override the behavior of forced parameterization by specifying that simple parameterization be attempted on a single query, and any other queries that are syntactically equivalent but differ only in their parameter values. Conversely, you can specify that forced parameterization be attempted on only a set of syntactically equivalent queries, even if forced parameterization is disabled in the database. Use [plan guides](<../../Plan_Guides/plan_guides/_index.md>) for this purpose.

> **Note**
> When the `PARAMETERIZATION` option is set to `FORCED`, the reporting of error messages can differ from when the `PARAMETERIZATION` option is set to `SIMPLE`: multiple error messages might be reported under forced parameterization, where fewer messages would be reported under simple parameterization, and the line numbers in which errors occur can be reported incorrectly.

When forced parameterization is enabled, simple parameterization can still occur. For example, the following query can't be parameterized according to the rules of forced parameterization:

```sql
SELECT *
FROM Person.Address
WHERE AddressID = 1 + 2;
```

However, it can be parameterized according to simple parameterization rules. When forced parameterization is tried but fails, simple parameterization is still subsequently tried.
