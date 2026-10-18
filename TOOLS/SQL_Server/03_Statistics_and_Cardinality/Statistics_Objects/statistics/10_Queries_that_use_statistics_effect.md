---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects/statistics/10_Queries_that_use_statistics_effect"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Statistics - Queries that use statistics effectively

[← Determine which statistics the Query Optimizer used](<09_Determine_which_statistics_the_Que.md>) · [Related content →](<11_Related_content.md>) · section 10/11 of [Statistics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - The Query Optimizer uses statistics to create query plans that improve query performance. Learn about concepts and guidelines for using query optimization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics](https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Certain query implementations, such as local variables and complex expressions in the query predicate, can lead to suboptimal query plans. To avoid these problems, follow query design guidelines for using statistics effectively. For more information about query predicates, see [Search condition](https://learn.microsoft.com/en-us/sql/t-sql/queries/search-condition-transact-sql).

You can improve query plans by applying query design guidelines that use statistics effectively to improve *cardinality estimates* for expressions, variables, and functions used in query predicates. When the Query Optimizer doesn't know the value of an expression, variable, or function, it doesn't know which value to look up in the histogram and therefore can't retrieve the best cardinality estimate from the histogram. Instead, the Query Optimizer bases the cardinality estimate on the average number of rows per distinct value for all of the sampled rows in the histogram. This situation leads to suboptimal cardinality estimates and can hurt query performance. For more information about histograms, see the [histogram](#histogram) section in this article or [sys.dm_db_stats_histogram](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-stats-histogram-transact-sql).

The following guidelines describe how to write queries to improve query plans by improving cardinality estimates.

<a id="improving-cardinality-estimates-for-expressions"></a>

### Improve cardinality estimates for expressions

To improve cardinality estimates for expressions, follow these guidelines:

- Whenever possible, simplify expressions that contain constants. The Query Optimizer doesn't evaluate all functions and expressions that contain constants before it determines cardinality estimates. For example, simplify the expression `ABS(-100)` to `100`.
- If the expression uses multiple variables, consider creating a computed column for the expression, and then create statistics or an index on the computed column. For example, the query predicate `WHERE PRICE + Tax > 100` might have a better cardinality estimate if you create a computed column for the expression `Price + Tax`.

<a id="improving-cardinality-estimates-for-variables-and-functions"></a>

### Improve cardinality estimates for variables and functions

To improve cardinality estimates for variables and functions, follow these guidelines:

- If the query predicate uses a local variable, consider rewriting the query to use a parameter instead of a local variable. The Query Optimizer doesn't know the value of a local variable when it creates the query execution plan. When a query uses a parameter, the Query Optimizer uses the cardinality estimate for the first actual parameter value that the stored procedure receives.

- Consider using a standard table or temporary table to hold the results of multistatement table-valued functions. The Query Optimizer doesn't create statistics for multistatement table-valued functions. By using this approach, the Query Optimizer can create statistics on the table columns and use them to create a better query plan.

- Consider using a standard table or temporary table as a replacement for table variables. The Query Optimizer doesn't create statistics for table variables. By using this approach, the Query Optimizer can create statistics on the table columns and use them to create a better query plan. There are tradeoffs in determining whether to use a temporary table or a table variable. Table variables used in stored procedures cause fewer recompilations of the stored procedure than temporary tables. Depending on the application, using a temporary table instead of a table variable might not improve performance.

- If a stored procedure contains a query that uses a passed-in parameter, avoid changing the parameter value within the stored procedure before using it in the query. The cardinality estimates for the query are based on the passed-in parameter value and not the updated value. To avoid changing the parameter value, you can rewrite the query to use two stored procedures.

  For example, the following stored procedure `Sales.GetRecentSales` changes the value of the parameter `@date` when `@date` is `NULL`.

  ```sql
  USE AdventureWorks2022;
  GO

  IF OBJECT_ID('Sales.GetRecentSales', 'P') IS NOT NULL
      DROP PROCEDURE Sales.GetRecentSales;
  GO

  CREATE PROCEDURE Sales.GetRecentSales
  @date DATETIME
  AS
  BEGIN
      IF @date IS NULL
          SET @date = DATEADD(MONTH, -3,
              (SELECT MAX(ORDERDATE)
              FROM Sales.SalesOrderHeader));
      SELECT *
      FROM Sales.SalesOrderHeader AS h, Sales.SalesOrderDetail AS d
      WHERE h.SalesOrderID = d.SalesOrderID
          AND h.OrderDate > @date;
  END
  GO
  ```

  If the first call to the stored procedure `Sales.GetRecentSales` passes a `NULL` for the `@date` parameter, the Query Optimizer compiles the stored procedure with the cardinality estimate for `@date = NULL` even though the query predicate isn't called with `@date = NULL`. This cardinality estimate might be significantly different from the number of rows in the actual query result. As a result, the Query Optimizer might choose a suboptimal query plan. To help avoid this problem, you can rewrite the stored procedure into two procedures as follows:

  ```sql
  USE AdventureWorks2022;
  GO

  IF OBJECT_ID('Sales.GetNullRecentSales', 'P') IS NOT NULL
      DROP PROCEDURE Sales.GetNullRecentSales;
  GO

  CREATE PROCEDURE Sales.GetNullRecentSales
  @date DATETIME
  AS
  BEGIN
      IF @date IS NULL
          SET @date = DATEADD(MONTH, -3,
              (SELECT MAX(ORDERDATE)
              FROM Sales.SalesOrderHeader));
      EXECUTE Sales.GetNonNullRecentSales @date;
  END
  GO

  IF OBJECT_ID('Sales.GetNonNullRecentSales', 'P') IS NOT NULL
      DROP PROCEDURE Sales.GetNonNullRecentSales;
  GO

  CREATE PROCEDURE Sales.GetNonNullRecentSales
  @date DATETIME
  AS
  BEGIN
      SELECT *
      FROM Sales.SalesOrderHeader AS h, Sales.SalesOrderDetail AS d
      WHERE h.SalesOrderID = d.SalesOrderID
          AND h.OrderDate > @date;
  END
  GO
  ```

<a id="improving-cardinality-estimates-with-query-hints"></a>

### Improve cardinality estimates with query hints

To improve cardinality estimates for local variables, use the `OPTIMIZE FOR <value>` or `OPTIMIZE FOR UNKNOWN` query hints with `RECOMPILE`. For more information, see [Query hints](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query).

For some applications, recompiling the query each time it executes might take too much time. The `OPTIMIZE FOR` query hint can help even if you don't use the `RECOMPILE` option. For example, you could add an `OPTIMIZE FOR` option to the stored procedure `Sales.GetRecentSales` to specify a specific date. The following example adds the `OPTIMIZE FOR` option to the `Sales.GetRecentSales` procedure.

```sql
USE AdventureWorks2022;
GO

IF OBJECT_ID('Sales.GetRecentSales', 'P') IS NOT NULL
    DROP PROCEDURE Sales.GetRecentSales;
GO

CREATE PROCEDURE Sales.GetRecentSales
@date DATETIME
AS
BEGIN
    IF @date IS NULL
        SET @date = DATEADD(MONTH, -3,
            (SELECT MAX(ORDERDATE)
            FROM Sales.SalesOrderHeader));
    SELECT *
    FROM Sales.SalesOrderHeader AS h, Sales.SalesOrderDetail AS d
    WHERE h.SalesOrderID = d.SalesOrderID AND h.OrderDate > @date
    OPTION (OPTIMIZE FOR (@date = '2004-05-01 00:00:00.000'));
END
GO
```

<a id="improving-cardinality-estimates-with-plan-guides"></a>

### Improve cardinality estimates with plan guides

For some applications, query design guidelines might not apply because you can't change the query or the `RECOMPILE` query hint might cause too many recompiles. Use plan guides to specify other hints, such as `USE PLAN`, to control the behavior of the query while investigating application changes with the application vendor. For more information about plan guides, see [Plan Guides](<../../../04_Query_Processing/Plan_Guides/plan_guides/_index.md>).

 In SQL Server 2022 and later versions, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric, consider Query Store hints to force plans, instead of plan guides. For more information, see [Query Store hints](<../../../04_Query_Processing/Query_Store/query_store_hints/_index.md>).

## Platform support

In Fabric Data Warehouse and the SQL analytics endpoint, only single-column histogram statistics can be manually created or modified. In Fabric Data Warehouse and the SQL analytics endpoint, only single-column histogram statistics can be manually updated with `UPDATE STATISTICS`. The `sp_updatestats` stored procedure isn't supported in Fabric Data Warehouse or the SQL analytics endpoint. For more information, see [Statistics in Fabric Data Warehouse](https://learn.microsoft.com/en-us/fabric/data-warehouse/statistics).
