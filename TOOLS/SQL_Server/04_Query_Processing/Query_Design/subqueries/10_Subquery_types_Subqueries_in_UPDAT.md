---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Design/subqueries/10_Subquery_types_Subqueries_in_UPDAT"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Design"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Subqueries (SQL Server) - Subquery types - Subqueries in UPDATE, DELETE, and INSERT statements

[← Subquery types - Subqueries with NOT IN](<09_Subquery_types_Subqueries_with_NOT.md>) · [Subquery types - Subqueries with comparison operators →](<11_Subquery_types_Subqueries_with_com.md>) · section 10/16 of [Subqueries (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/16)** - Look at an example of a subquery, which is a query that is nested in a SELECT, INSERT, UPDATE, or DELETE statement, or inside another subquery in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries](https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Subqueries can be nested in the `UPDATE`, `DELETE`, `INSERT`, and `SELECT` data manipulation (DML) statements.

The following example doubles the value in the `ListPrice` column in the `Production.Product` table. The subquery in the `WHERE` clause references the `Purchasing.ProductVendor` table to restrict the rows updated in the *Product* table to just those supplied by `BusinessEntity` `1540`.

```sql
USE AdventureWorks2022;
GO
UPDATE Production.Product
SET ListPrice = ListPrice * 2
WHERE ProductID IN
    (SELECT ProductID
     FROM Purchasing.ProductVendor
     WHERE BusinessEntityID = 1540);
GO
```

Here's an equivalent `UPDATE` statement using a join:

```sql
USE AdventureWorks2022;
GO
UPDATE Production.Product
SET ListPrice = ListPrice * 2
FROM Production.Product AS p
INNER JOIN Purchasing.ProductVendor AS pv
    ON p.ProductID = pv.ProductID AND BusinessEntityID = 1540;
GO
```

For clarity in case the same table is itself referenced in other subqueries, use the target table's alias:

```sql
USE AdventureWorks2022;
GO
UPDATE p
SET ListPrice = ListPrice * 2
FROM Production.Product AS p
INNER JOIN Purchasing.ProductVendor AS pv
    ON p.ProductID = pv.ProductID AND BusinessEntityID = 1540;
GO
```

<a id="comparison"></a>
