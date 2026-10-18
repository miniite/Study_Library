---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Design/subqueries/15_Subquery_types_Subqueries_used_in"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Design"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Subqueries (SQL Server) - Subquery types - Subqueries used in place of an expression

[← Subquery types - Subqueries with `NOT EXISTS`](<14_Subquery_types_Subqueries_with_NOT.md>) · [Related content →](<16_Related_content.md>) · section 15/16 of [Subqueries (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/16)** - Look at an example of a subquery, which is a query that is nested in a SELECT, INSERT, UPDATE, or DELETE statement, or inside another subquery in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries](https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Transact-SQL, a subquery can be substituted anywhere an expression can be used in `SELECT`, `UPDATE`, `INSERT`, and `DELETE` statements, except in an `ORDER BY` list.

The following example illustrates how you might use this enhancement. This query finds the prices of all mountain bike products, their average price, and the difference between the price of each mountain bike and the average price.

```sql
USE AdventureWorks2022;
GO
SELECT [Name], ListPrice,
(SELECT AVG(ListPrice) FROM Production.Product) AS Average,
    ListPrice - (SELECT AVG(ListPrice) FROM Production.Product)
    AS Difference
FROM Production.Product
WHERE ProductSubcategoryID = 1;
GO
```
