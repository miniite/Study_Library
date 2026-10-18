---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Design/subqueries"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Design"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Subqueries (SQL Server)

**Learn page, split into 16 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries)

<!-- explainer:start -->
> **From Microsoft Learn** - Look at an example of a subquery, which is a query that is nested in a SELECT, INSERT, UPDATE, or DELETE statement, or inside another subquery in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries](https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

A subquery is a query that is nested inside a `SELECT`, `INSERT`, `UPDATE`, or `DELETE` statement, or inside another subquery.

The code samples in this article use the `AdventureWorks2025`, `AdventureWorksDW2025`, or `AdventureWorksLT2025` sample database, which you can download from the [Azure Data SQL Samples Repository](https://github.com/microsoft/sql-server-samples) GitHub repository.

A subquery can be used anywhere an expression is allowed. In this example, a subquery is used as a column expression named MaxUnitPrice in a `SELECT` statement.

```sql
USE AdventureWorks2022;
GO
SELECT Ord.SalesOrderID, Ord.OrderDate,
    (SELECT MAX(OrdDet.UnitPrice)
     FROM Sales.SalesOrderDetail AS OrdDet
     WHERE Ord.SalesOrderID = OrdDet.SalesOrderID) AS MaxUnitPrice
FROM Sales.SalesOrderHeader AS Ord;
GO
```

<a id="fundamentals"></a>

## Sections (read in order)

1. [Subquery fundamentals](<01_Subquery_fundamentals.md>)
2. [Subquery rules](<02_Subquery_rules.md>)
3. [Qualify column names in subqueries](<03_Qualify_column_names_in_subqueries.md>)
4. [Multiple levels of nesting](<04_Multiple_levels_of_nesting.md>)
5. [Correlated subqueries](<05_Correlated_subqueries.md>)
6. [Subquery types](<06_Subquery_types.md>)
7. [Subquery types - Subqueries with table aliases](<07_Subquery_types_Subqueries_with_tab.md>)
8. [Subquery types - Subqueries with IN](<08_Subquery_types_Subqueries_with_IN.md>)
9. [Subquery types - Subqueries with NOT IN](<09_Subquery_types_Subqueries_with_NOT.md>)
10. [Subquery types - Subqueries in UPDATE, DELETE, and INSERT statements](<10_Subquery_types_Subqueries_in_UPDAT.md>)
11. [Subquery types - Subqueries with comparison operators](<11_Subquery_types_Subqueries_with_com.md>)
12. [Subquery types - Comparison operators modified by `ANY`, `SOME`, or `ALL`](<12_Subquery_types_Comparison_operator.md>)
13. [Subquery types - Subqueries with `EXISTS`](<13_Subquery_types_Subqueries_with_EXI.md>)
14. [Subquery types - Subqueries with `NOT EXISTS`](<14_Subquery_types_Subqueries_with_NOT.md>)
15. [Subquery types - Subqueries used in place of an expression](<15_Subquery_types_Subqueries_used_in.md>)
16. [Related content](<16_Related_content.md>)
