---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/09_SQL_statement_processing_View_reso"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - SQL statement processing - View resolution

[← SQL statement processing - Worktables](<08_SQL_statement_processing_Worktable.md>) · [SQL statement processing - Use hints with views →](<10_SQL_statement_processing_Use_hints.md>) · section 9/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Database Engine query processor treats indexed and nonindexed views differently:

- The database stores the rows of an indexed view in the same format as a table. If the Query Optimizer decides to use an indexed view in a query plan, it treats the indexed view the same way as a base table.
- Only the definition of a nonindexed view is stored, not the rows of the view. The Query Optimizer incorporates the logic from the view definition into the execution plan it builds for the T-SQL statement that references the nonindexed view.

The logic the Query Optimizer uses to decide when to use an indexed view is similar to the logic it uses to decide when to use an index on a table. If the data in the indexed view covers all or part of the T-SQL statement, and the Query Optimizer determines that an index on the view is the low-cost access path, it chooses the index regardless of whether the query references the view by name.

When a T-SQL statement references a nonindexed view, the parser and Query Optimizer analyze the source of both the T-SQL statement and the view and then resolve them into a single execution plan. The T-SQL statement and the view don't have separate plans.

For example, consider the following view:

```sql
USE AdventureWorks2025;
GO

CREATE VIEW EmployeeName AS
    SELECT h.BusinessEntityID,
           p.LastName,
           p.FirstName
    FROM HumanResources.Employee AS h
         INNER JOIN Person.Person AS p
             ON h.BusinessEntityID = p.BusinessEntityID;
GO
```

Based on this view, both of these T-SQL statements perform the same operations on the base tables and produce the same results:

```sql
USE AdventureWorks2025;
GO

/* SELECT referencing the EmployeeName view. */
SELECT LastName AS EmployeeLastName,
       SalesOrderID,
       OrderDate
FROM Sales.SalesOrderHeader AS soh
     INNER JOIN dbo.EmployeeName AS EmpN
         ON (soh.SalesPersonID = EmpN.BusinessEntityID)
WHERE OrderDate > '20230531';

/* SELECT referencing the Person and Employee tables directly. */
SELECT LastName AS EmployeeLastName,
       SalesOrderID,
       OrderDate
FROM HumanResources.Employee AS e
     INNER JOIN Sales.SalesOrderHeader AS soh
         ON soh.SalesPersonID = e.BusinessEntityID
     INNER JOIN Person.Person AS p
         ON e.BusinessEntityID = p.BusinessEntityID
WHERE OrderDate > '20230531';
```

The SQL Server Management Studio (SSMS) Showplan feature shows that the relational engine builds the same execution plan for both of these `SELECT` statements.
