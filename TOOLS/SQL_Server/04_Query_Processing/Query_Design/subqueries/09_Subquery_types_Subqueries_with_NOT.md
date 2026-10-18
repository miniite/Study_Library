---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Design/subqueries/09_Subquery_types_Subqueries_with_NOT"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Design"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Subqueries (SQL Server) - Subquery types - Subqueries with NOT IN

[← Subquery types - Subqueries with IN](<08_Subquery_types_Subqueries_with_IN.md>) · [Subquery types - Subqueries in UPDATE, DELETE, and INSERT statements →](<10_Subquery_types_Subqueries_in_UPDAT.md>) · section 9/16 of [Subqueries (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/16)** - Look at an example of a subquery, which is a query that is nested in a SELECT, INSERT, UPDATE, or DELETE statement, or inside another subquery in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries](https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Subqueries introduced with the keyword `NOT IN` also return a list of zero or more values.
The following query finds the names of the products that aren't finished bicycles.

```sql
USE AdventureWorks2022;
GO
SELECT [Name]
FROM Production.Product
WHERE ProductSubcategoryID NOT IN
    (SELECT ProductSubcategoryID
     FROM Production.ProductSubcategory
     WHERE [Name] = 'Mountain Bikes'
        OR [Name] = 'Road Bikes'
        OR [Name] = 'Touring Bikes');
GO
```

This statement can't be converted to a join. The analogous not-equal join has a different meaning: It finds the names of products that are in some subcategory that isn't a finished bicycle.

<a id="upsert"></a>
