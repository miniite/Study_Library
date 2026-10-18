---
id: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/joins/06_Null_values_and_joins"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/joins"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Joins (SQL Server) - Null values and joins

[← Adaptive joins](<05_Adaptive_joins.md>) · [overview ↑](<_index.md>) · section 6/6 of [Joins (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn about the types of join operations that SQL Server employs. SQL Server supports vertical table partitioning, or columnar storage, using join operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/joins](https://learn.microsoft.com/en-us/sql/relational-databases/performance/joins); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When there are null values in the columns of the tables being joined, the null values don't match each other. The presence of null values in a column from one of the tables being joined can be returned only by using an outer join (unless the `WHERE` clause excludes null values).

Here are two tables that each have `NULL` in the column that will participate in the join:

```
table1                          table2
a           b                   c            d
-------     ------              -------      ------
      1        one                 NULL         two
   NULL      three                    4        four
      4      join4
```

A join that compares the values in column `a` against column `c` doesn't get a match on the columns that have values of `NULL`:

```sql
SELECT *
FROM table1 t1 JOIN table2 t2
   ON t1.a = t2.c
ORDER BY t1.a;
GO
```

Only one row with the value of `4` in columns `a` and `c` is returned:

```
a           b      c           d
----------- ------ ----------- ------
4           join4  4           four

(1 row(s) affected)
```

Null values returned from a base table are also difficult to distinguish from the null values returned from an outer join. For example, the following `SELECT` statement does a left outer join on these two tables:

```sql
SELECT *
FROM table1 t1 LEFT OUTER JOIN table2 t2
   ON t1.a = t2.c
ORDER BY t1.a;
GO
```

Here's the result set.

```output
a           b      c           d
----------- ------ ----------- ------
NULL        three  NULL        NULL
1           one    NULL        NULL
4           join4  4           four

(3 row(s) affected)
```

The results don't make it easy to distinguish a `NULL` in the data from a `NULL` that represents a failure to join. When `NULL` values are present in data being joined, it's usually preferable to omit them from the results by using a regular join.

## Related content

- [Logical and physical showplan operator reference](<../showplan_logical_and_physical_operators_refer/_index.md>)
- [Comparison Operators (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/comparison-operators-transact-sql)
- [Data type conversion (Database Engine)](https://learn.microsoft.com/en-us/sql/t-sql/data-types/data-type-conversion-database-engine)
- [Subqueries (SQL Server)](<../../Query_Design/subqueries/_index.md>)
- [Adaptive Joins](<../../Intelligent_Query_Processing/intelligent_query_processing_details/01_Batch_mode_Adaptive_Joins_Interlea.md#batch-mode-adaptive-joins>)
- [FROM clause plus JOIN, APPLY, PIVOT (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/queries/from-transact-sql)
