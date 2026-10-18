---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/06_SQL_statement_processing_Constant"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - SQL statement processing - Constant folding and expression evaluation

[← SQL statement processing - Process a SELECT statement](<05_SQL_statement_processing_Process_a.md>) · [SQL statement processing - Process other statements →](<07_SQL_statement_processing_Process_o.md>) · section 6/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Database Engine evaluates some constant expressions early to improve query performance. This optimization technique used by the Query Optimizer aims to simplify expressions at compile time rather than at runtime. It involves evaluating constant expressions during query compilation so that the resulting execution plan is more efficient. This process is referred to as *constant folding*. A constant is a T-SQL literal, such as `3`, `'ABC'`, `'2025-12-31'`, `1.0e3`, or `0x12345678`. For example, take this query:

```sql
SELECT *
FROM Orders
WHERE OrderDate < DATEADD(day, 30 * 12, '2025-01-01');
```

Here, `30 * 12` is a constant expression. The Database Engine evaluates this expression during compilation, and can rewrite the query internally as:

```sql
SELECT *
FROM Orders
WHERE OrderDate < DATEADD(day, 360, '2025-01-01');
```

#### Foldable expressions

The Database Engine uses constant folding with the following types of expressions:

- Arithmetic expressions, such as `1 + 1` and `5 / 3 * 2`, that contain only constants.
- Logical expressions, such as `1 = 1` and `1 > 2 AND 3 > 4`, that contain only constants.
- Built-in functions that the Database Engine considers foldable, including `CAST` and `CONVERT`. Generally, an intrinsic function is foldable if it's a function of its inputs only and not other contextual information, such as `SET` options, language settings, database options, and encryption keys. Nondeterministic functions aren't foldable. Deterministic built-in functions are foldable, with some exceptions.
- Deterministic methods of CLR user-defined types and deterministic scalar-valued CLR user-defined functions. For more information, see [Constant Folding for CLR User-Defined Functions and Methods](https://learn.microsoft.com/en-us/previous-versions/sql/2014/database-engine/behavior-changes-to-database-engine-features-in-sql-server-2014#constant-folding-for-clr-user-defined-functions-and-methods).

> **Note**
> An exception is made for large object types. If the output type of the folding process is a large object type (**text**, **ntext**, **image**, **nvarchar(max)**, **varchar(max)**, **varbinary(max)**, **json**, or **xml**), the Database Engine doesn't fold the expression.

#### Nonfoldable expressions

All other expression types aren't foldable. In particular, the following types of expressions aren't foldable:

- Nonconstant expressions such as an expression whose result depends on the value of a column.
- Expressions whose results depend on a local variable or parameter, such as `@x`.
- Nondeterministic functions.
- User-defined T-SQL functions.
- Expressions whose results depend on language settings.
- Expressions whose results depend on `SET` options.
- Expressions whose results depend on server configuration options.

#### Examples of foldable and nonfoldable constant expressions

Consider the following query:

```sql
USE AdventureWorks2025;
GO

SELECT *
FROM Sales.SalesOrderHeader AS s
     INNER JOIN Sales.SalesOrderDetail AS d
         ON s.SalesOrderID = d.SalesOrderID
WHERE TotalDue > 117.00 + 1000.00;
```

If the `PARAMETERIZATION` database option isn't set to `FORCED` for this query, the expression `117.00 + 1000.00` is evaluated and replaced by its result, `1117.00`, before the query is compiled. Benefits of this constant folding include:

- The expression doesn't have to be evaluated repeatedly at run time.
- The value of the expression after it's evaluated is used by the Query Optimizer to estimate the size of the result set of the portion of the query `TotalDue > 117.00 + 1000.00`.

On the other hand, if `dbo.f` is a user-defined scalar function, the expression `dbo.f(100)` isn't folded, because the Database Engine doesn't fold expressions that involve user-defined functions, even if they're deterministic. For more information about parameterization, see [Forced parameterization](#forced-parameterization).

#### Expression evaluation

In addition, some expressions that aren't constant folded but whose arguments are known at compile time, whether the arguments are parameters or constants, are evaluated by the result-set size (cardinality) estimator that is part of the optimizer during optimization.

Specifically, the following built-in functions and special operators are evaluated at compile time if all their inputs are known: `UPPER`, `LOWER`, `RTRIM`, `DATEPART( YY only )`, `GETDATE`, `CAST`, and `CONVERT`. The following operators are also evaluated at compile time if all their inputs are known:

- Arithmetic operators: `+`, `-`, `*`, `/`, unary `-`
- Logical operators: `AND`, `OR`, `NOT`
- Comparison operators: `<`, `>`, `<=`, `>=`, `<>`, `LIKE`, `IS NULL`, `IS NOT NULL`

No other functions or operators are evaluated by the Query Optimizer during cardinality estimation.

#### Examples of compile-time expression evaluation

Consider this stored procedure:

```sql
USE AdventureWorks2025;
GO

CREATE PROCEDURE MyProc
(
    @d DATETIME
)
AS
SELECT COUNT(*)
FROM Sales.SalesOrderHeader
WHERE OrderDate > @d + 1;
```

During optimization of the `SELECT` statement in the procedure, the Query Optimizer tries to evaluate the expected cardinality of the result set for the condition `OrderDate > @d + 1`. The expression `@d + 1` isn't constant-folded, because `@d` is a parameter. However, at optimization time, the value of the parameter is known. This value allows the Query Optimizer to accurately estimate the size of the result set, which helps it select a good query plan.

Now consider an example similar to the previous one, except that a local variable `@d2` replaces `@d + 1` in the query and the expression is evaluated in a `SET` statement instead of in the query.

```sql
USE AdventureWorks2025;
GO

CREATE PROCEDURE MyProc2
(
    @d DATETIME
)
AS
BEGIN
    DECLARE @d2 AS DATETIME;
    SET @d2 = @d + 1;
    SELECT COUNT(*)
    FROM Sales.SalesOrderHeader
    WHERE OrderDate > @d2;
END
```

When the `SELECT` statement in `MyProc2` is optimized in the Database Engine, the value of `@d2` isn't known. Therefore, the Query Optimizer uses a default estimate for the selectivity of `OrderDate > @d2` (in this case 30 percent).
