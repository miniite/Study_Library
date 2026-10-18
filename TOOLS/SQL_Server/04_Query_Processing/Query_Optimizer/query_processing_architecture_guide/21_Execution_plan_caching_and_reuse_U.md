---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/21_Execution_plan_caching_and_reuse_U"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Execution plan caching and reuse - Use explicit parameters for plan reuse

[← Execution plan caching and reuse - Recompile execution plans](<20_Execution_plan_caching_and_reuse_R.md>) · [Execution plan caching and reuse - Simple parameterization →](<22_Execution_plan_caching_and_reuse_S.md>) · section 21/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 21/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Using parameters, including named parameters in ADO.NET applications and parameter markers in OLE DB and ODBC applications, can increase the reuse of execution plans.

> **Warning**
> Always validate user input by testing type, length, format, and range. For more information, see [SQL injection](https://learn.microsoft.com/en-us/sql/relational-databases/security/sql-injection).

The only difference between the following two `SELECT` statements is the values that are compared in the `WHERE` clause:

```sql
SELECT *
FROM Production.Product
WHERE ProductSubcategoryID = 1;
```

```sql
SELECT *
FROM Production.Product
WHERE ProductSubcategoryID = 4;
```

The only difference between the execution plans for these queries is the value stored for the comparison against the `ProductSubcategoryID` column. While the goal is for the Database Engine to always recognize that the statements generate essentially the same plan and reuse the plans, the Database Engine sometimes doesn't detect this similarity in complex T-SQL statements.

Separating constants from the T-SQL statement by using parameters helps the relational engine recognize duplicate plans. Use parameters in the following ways:

- In T-SQL, use `sp_executesql`:

  ```sql
  DECLARE @MyIntParm AS INT;

  SET @MyIntParm = 1;

  EXECUTE sp_executesql N'SELECT *
     FROM AdventureWorks2025.Production.Product
     WHERE ProductSubcategoryID = @Parm', N'@Parm INT', @MyIntParm;
  ```

  This method is recommended for T-SQL scripts, stored procedures, or triggers that generate SQL statements dynamically.

- ADO.NET with `SqlClient` uses named parameters, such as `@Parm`. OLE DB and ODBC use parameter markers. Parameter markers are question marks (`?`) that replace a constant in a SQL statement and are bound to a program variable. For example, you would do the following in an ODBC application:

  - Use `SQLBindParameter` to bind an integer variable to the first parameter marker in a SQL statement.
  - Put the integer value in the variable.
  - Execute the statement, specifying the parameter marker (`?`):

    ```vb
    SQLExecDirect(hstmt,
      "SELECT *
      FROM AdventureWorks2025.Production.Product
      WHERE ProductSubcategoryID = ?",
      SQL_NTS);
     ```

  The SQL Server Native Client OLE DB Provider and the SQL Server Native Client ODBC driver use `sp_executesql` to send statements to SQL Server when parameter markers are used in applications.

- Write stored procedures, which use parameters by design.

If you don't explicitly build parameters into the design of your applications, you can also rely on the Query Optimizer to automatically parameterize certain queries by using the default behavior of simple parameterization. Alternatively, you can force the Query Optimizer to consider parameterizing all queries in the database by setting the `PARAMETERIZATION` option of the `ALTER DATABASE` statement to `FORCED`.
