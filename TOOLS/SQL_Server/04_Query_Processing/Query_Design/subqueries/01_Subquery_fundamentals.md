---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Design/subqueries/01_Subquery_fundamentals"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Design"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Subqueries (SQL Server) - Subquery fundamentals

[← overview](<_index.md>) · [Subquery rules →](<02_Subquery_rules.md>) · section 1/16 of [Subqueries (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/16)** - Look at an example of a subquery, which is a query that is nested in a SELECT, INSERT, UPDATE, or DELETE statement, or inside another subquery in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries](https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A subquery is also called an inner query or inner select, while the statement containing a subquery is also called an outer query or outer select.

Many Transact-SQL statements that include subqueries can be alternatively formulated as joins. Other questions can be posed only with subqueries. In Transact-SQL, there's usually no performance difference between a statement that includes a subquery and a semantically equivalent version that doesn't. For architectural information on how SQL Server processes queries, see [SQL statement processing](<../../Query_Optimizer/query_processing_architecture_guide/02_SQL_statement_processing.md#sql-statement-processing>). However, in some cases where existence must be checked, a join yields better performance. Otherwise, the nested query must be processed for each result of the outer query to ensure elimination of duplicates. In such cases, a join approach would yield better results.

The following example shows both a subquery `SELECT` and a join `SELECT` that return the same result set and execution plan:

```sql
USE AdventureWorks2022;
GO

/* SELECT statement built using a subquery. */
SELECT [Name]
FROM Production.Product
WHERE ListPrice =
    (SELECT ListPrice
     FROM Production.Product
     WHERE [Name] = 'Chainring Bolts' );
GO

/* SELECT statement built using a join that returns
   the same result set. */
SELECT Prd1.[Name]
FROM Production.Product AS Prd1
     JOIN Production.Product AS Prd2
       ON (Prd1.ListPrice = Prd2.ListPrice)
WHERE Prd2.[Name] = 'Chainring Bolts';
GO
```

A subquery nested in the outer `SELECT` statement has the following components:

- A regular `SELECT` query including the regular select list components.
- A regular `FROM` clause including one or more table or view names.
- An optional `WHERE` clause.
- An optional `GROUP BY` clause.
- An optional `HAVING` clause.

The `SELECT` query of a subquery is always enclosed in parentheses. It can't include a `COMPUTE` or `FOR BROWSE` clause, and can only include an `ORDER BY` clause when a `TOP` clause is also specified.

A subquery can be nested inside the `WHERE` or `HAVING` clause of an outer `SELECT`, `INSERT`, `UPDATE`, or `DELETE` statement, or inside another subquery. Up to 32 levels of nesting is possible, although the limit varies based on available memory and the complexity of other expressions in the query. Individual queries don't support nesting up to 32 levels. A subquery can appear anywhere an expression can be used, if it returns a single value.

If a table appears only in a subquery and not in the outer query, then columns from that table can't be included in the output (the select list of the outer query).

Statements that include a subquery usually take one of these formats:

- `WHERE expression [NOT] IN (subquery)`
- `WHERE expression comparison_operator [ANY | ALL] (subquery)`
- `WHERE [NOT] EXISTS (subquery)`

In some Transact-SQL statements, the subquery can be evaluated as if it were an independent query. Conceptually, the subquery results are substituted into the outer query (although this isn't necessarily how SQL Server actually processes Transact-SQL statements with subqueries).

There are three basic types of subqueries. Those that:

- Operate on lists introduced with `IN`, or those that a comparison operator modified by `ANY` or `ALL`.
- Are introduced with an unmodified comparison operator and must return a single value.
- Are existence tests introduced with `EXISTS`.

<a id="rules"></a>
