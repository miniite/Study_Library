---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Design/subqueries/03_Qualify_column_names_in_subqueries"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Design"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Subqueries (SQL Server) - Qualify column names in subqueries

[← Subquery rules](<02_Subquery_rules.md>) · [Multiple levels of nesting →](<04_Multiple_levels_of_nesting.md>) · section 3/16 of [Subqueries (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/16)** - Look at an example of a subquery, which is a query that is nested in a SELECT, INSERT, UPDATE, or DELETE statement, or inside another subquery in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries](https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the following example, the `BusinessEntityID` column in the `WHERE` clause of the outer query is implicitly qualified by the table name in the outer query `FROM` clause (`Sales.Store`). The reference to `CustomerID` in the select list of the subquery is qualified by the subquery `FROM` clause, that is, by the `Sales.Customer` table.

```sql
USE AdventureWorks2022;
GO
SELECT [Name]
FROM Sales.Store
WHERE BusinessEntityID NOT IN
    (SELECT CustomerID
     FROM Sales.Customer
     WHERE TerritoryID = 5);
GO
```

The general rule is that column names in a statement are implicitly qualified by the table referenced in the `FROM` clause at the same level. If a column doesn't exist in the table referenced in the `FROM` clause of a subquery, it's implicitly qualified by the table referenced in the `FROM` clause of the outer query.

Here's what the query looks like with these implicit assumptions specified:

```sql
USE AdventureWorks2022;
GO
SELECT [Name]
FROM Sales.Store
WHERE Sales.Store.BusinessEntityID NOT IN
    (SELECT Sales.Customer.CustomerID
     FROM Sales.Customer
     WHERE TerritoryID = 5);
GO
```

It's never wrong to state the table name explicitly, and it's always possible to override implicit assumptions about table names with explicit qualifications.

> **Important**
> If a column is referenced in a subquery that doesn't exist in the table referenced by the subquery's `FROM` clause, but exists in a table referenced by the outer query's `FROM` clause, the query executes without error. SQL Server implicitly qualifies the column in the subquery with the table name in the outer query.

<a id="nesting"></a>
