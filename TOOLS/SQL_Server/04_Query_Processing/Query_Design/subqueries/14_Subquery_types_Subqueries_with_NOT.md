---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Design/subqueries/14_Subquery_types_Subqueries_with_NOT"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Design"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Subqueries (SQL Server) - Subquery types - Subqueries with `NOT EXISTS`

[← Subquery types - Subqueries with `EXISTS`](<13_Subquery_types_Subqueries_with_EXI.md>) · [Subquery types - Subqueries used in place of an expression →](<15_Subquery_types_Subqueries_used_in.md>) · section 14/16 of [Subqueries (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/16)** - Look at an example of a subquery, which is a query that is nested in a SELECT, INSERT, UPDATE, or DELETE statement, or inside another subquery in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries](https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`NOT EXISTS` works like `EXISTS`, except the `WHERE` clause is satisfied if no rows are returned by the subquery.

For example, to find the names of products that aren't in the wheels subcategory:

```sql
USE AdventureWorks2022;
GO
SELECT [Name]
FROM Production.Product
WHERE NOT EXISTS
    (SELECT *
     FROM Production.ProductSubcategory
     WHERE ProductSubcategoryID =
            Production.Product.ProductSubcategoryID
        AND [Name] = 'Wheels');
GO
```

<a id="expression"></a>
