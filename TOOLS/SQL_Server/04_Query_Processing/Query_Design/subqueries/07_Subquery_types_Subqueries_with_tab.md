---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Design/subqueries/07_Subquery_types_Subqueries_with_tab"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Design"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Subqueries (SQL Server) - Subquery types - Subqueries with table aliases

[← Subquery types](<06_Subquery_types.md>) · [Subquery types - Subqueries with IN →](<08_Subquery_types_Subqueries_with_IN.md>) · section 7/16 of [Subqueries (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/16)** - Look at an example of a subquery, which is a query that is nested in a SELECT, INSERT, UPDATE, or DELETE statement, or inside another subquery in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries](https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Many statements in which the subquery and the outer query refer to the same table can be stated as self-joins (joining a table to itself). For example, you can find addresses of employees from a particular state using a subquery:

```sql
USE AdventureWorks2022;
GO
SELECT StateProvinceID, AddressID
FROM Person.Address
WHERE AddressID IN
    (SELECT AddressID
     FROM Person.Address
     WHERE StateProvinceID = 39);
GO
```

Here's the result set.

```output
StateProvinceID AddressID
----------- -----------
39 942
39 955
39 972
39 22660

(4 row(s) affected)
```

Or you can use a self-join:

```sql
USE AdventureWorks2022;
GO
SELECT e1.StateProvinceID, e1.AddressID
FROM Person.Address AS e1
INNER JOIN Person.Address AS e2
ON e1.AddressID = e2.AddressID
AND e2.StateProvinceID = 39;
GO
```

Table aliases `e1` and `e2` are required because the table being joined to itself appears in two different roles. Aliases can also be used in nested queries that refer to the same table in an inner and outer query.

```sql
USE AdventureWorks2022;
GO
SELECT e1.StateProvinceID, e1.AddressID
FROM Person.Address AS e1
WHERE e1.AddressID IN
    (SELECT e2.AddressID
     FROM Person.Address AS e2
     WHERE e2.StateProvinceID = 39);
GO
```

Explicit table aliases make it clear that a reference to `Person.Address` in the subquery doesn't mean the same thing as the reference in the outer query.

<a id="in"></a>
