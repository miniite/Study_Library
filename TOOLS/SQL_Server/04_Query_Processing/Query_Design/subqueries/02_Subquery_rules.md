---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Design/subqueries/02_Subquery_rules"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Design"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Subqueries (SQL Server) - Subquery rules

[← Subquery fundamentals](<01_Subquery_fundamentals.md>) · [Qualify column names in subqueries →](<03_Qualify_column_names_in_subqueries.md>) · section 2/16 of [Subqueries (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/16)** - Look at an example of a subquery, which is a query that is nested in a SELECT, INSERT, UPDATE, or DELETE statement, or inside another subquery in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries](https://learn.microsoft.com/en-us/sql/relational-databases/performance/subqueries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A subquery is subject to the following restrictions:

- The select list of a subquery introduced with a comparison operator can include only one expression or column name (except that `EXISTS` and `IN` operate on `SELECT *` or a list, respectively).
- If the `WHERE` clause of an outer query includes a column name, it must be join-compatible with the column in the subquery select list.
- The **ntext**, **text**, and **image** data types can't be used in the select list of subqueries.
- Because they must return a single value, subqueries introduced by an unmodified comparison operator (one not followed by the keyword `ANY` or `ALL`) can't include `GROUP BY` and `HAVING` clauses.
- The `DISTINCT` keyword can't be used with subqueries that include `GROUP BY`.
- The `COMPUTE` and `INTO` clauses can't be specified.
- `ORDER BY` can only be specified when `TOP` is also specified.
- A view created by using a subquery can't be updated.
- The select list of a subquery introduced with `EXISTS`, by convention, has an asterisk (`*`) instead of a single column name. The rules for a subquery introduced with `EXISTS` are the same as those for a standard select list, because a subquery introduced with `EXISTS` creates an existence test and returns TRUE or FALSE, instead of data.

<a id="qualifying"></a>
