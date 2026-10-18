---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/22_Execution_plan_caching_and_reuse_S"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Execution plan caching and reuse - Simple parameterization

[← Execution plan caching and reuse - Use explicit parameters for plan reuse](<21_Execution_plan_caching_and_reuse_U.md>) · [Execution plan caching and reuse - Forced parameterization →](<23_Execution_plan_caching_and_reuse_F.md>) · section 22/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 22/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the Database Engine, using parameters or parameter markers in T-SQL statements increases the ability of the relational engine to match new T-SQL statements with existing, previously compiled execution plans.

> **Warning**
> Always validate user input by testing type, length, format, and range. For more information, see [SQL injection](https://learn.microsoft.com/en-us/sql/relational-databases/security/sql-injection).

If a T-SQL statement is executed without parameters, the Database Engine parameterizes the statement internally to increase the possibility of matching it against an existing execution plan. This process is called *parameterization*. The default is *simple parameterization*, and you can enable [forced parameterization](#forced-parameterization) for a database.

Consider this statement:

```sql
SELECT *
FROM Production.Product
WHERE ProductSubcategoryID = 1;
```

You can specify the value `1` at the end of the statement as a parameter. The relational engine builds the execution plan for this batch as if you specified a parameter in place of the value `1`. Because of this simple parameterization, the Database Engine recognizes that the following two statements generate essentially the same execution plan and reuses the first plan for the second statement:

```sql
SELECT *
FROM Production.Product
WHERE ProductSubcategoryID = 1;
```

```sql
SELECT *
FROM Production.Product
WHERE ProductSubcategoryID = 4;
```

When processing complex T-SQL statements, the relational engine can have difficulty determining which expressions can be parameterized. To increase the ability of the relational engine to match complex T-SQL statements to existing, unused execution plans, explicitly specify the parameters by using either `sp_executesql` or parameter markers.

> **Note**
> When you use the `+`, `-`, `*`, `/`, or `%` arithmetic operators to perform implicit or explicit conversion of **int**, **smallint**, **tinyint**, or **bigint** constant values to the **float**, **real**, **decimal**, or **numeric** data types, the Database Engine applies specific rules to calculate the type and precision of the expression results. These rules differ, depending on whether the query is parameterized. Therefore, similar expressions in queries can, in some cases, produce differing results.

Under the default behavior of simple parameterization, the Database Engine parameterizes a relatively small class of queries. However, you can specify that all queries in a database be parameterized, subject to certain limitations, by setting the `PARAMETERIZATION` option of the `ALTER DATABASE` command to `FORCED`. This change can improve the performance of databases that experience high volumes of concurrent queries by reducing the frequency of query compilations.

Alternatively, you can specify that a single query, and any others that are syntactically equivalent but differ only in their parameter values, be parameterized.

> **Tip**
> When you use an object-relational mapping (ORM) solution such as Entity Framework (EF), application queries like manual LINQ query trees or certain raw SQL queries might not be parameterized. This limitation impacts plan re-use and the ability to track queries in the Query Store. For more information, see [EF Query caching and parameterization](https://learn.microsoft.com/en-us/ef/core/performance/advanced-performance-topics) and [EF Raw SQL Queries](https://learn.microsoft.com/en-us/ef/core/querying/raw-sql).
