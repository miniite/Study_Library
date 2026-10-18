---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/supported_features_for_natively_compiled_t_sq/01_Query_Surface_Area_in_Native_Modul"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-features-for-natively-compiled-t-sql-modules"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported Features for Natively Compiled T-SQL Modules - Query Surface Area in Native Modules

[← overview](<_index.md>) · [Control-of-flow language →](<02_Control_of_flow_language.md>) · section 1/4 of [Supported Features for Natively Compiled T-SQL Modules](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn about T-SQL surface area and supported features in the body of natively compiled T-SQL modules, like stored procedures and scalar user-defined functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-features-for-natively-compiled-t-sql-modules](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-features-for-natively-compiled-t-sql-modules); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following query constructs are supported:  

CASE expression: CASE can be used in any statement or clause that allows a valid expression.
   - **Applies to:** SQL Server 2017 (14.x).  
    Beginning with SQL Server 2017 (14.x), CASE statements are now supported for natively compiled T-SQL modules.

SELECT clause:  

-   Columns and  name aliases (using either AS or = syntax).  

-   Scalar subqueries
    - **Applies to:** SQL Server 2016 (13.x).
      Beginning with SQL Server 2016 (13.x), scalar subqueries are now supported in natively compiled modules.

-   TOP*  

-   SELECT DISTINCT  
    - **Applies to:** SQL Server 2016 (13.x).
      Beginning with SQL Server 2016 (13.x), the DISTINCT operator is supported in natively compiled modules.

        - DISTINCT aggregates are not supported.  

-   UNION and UNION ALL
    - **Applies to:** SQL Server 2016 (13.x).
      Beginning with SQL Server 2016 (13.x), UNION and UNION ALL operators are now supported in natively compiled modules.

-   Variable assignments  

FROM clause:  

-   FROM \<memory optimized table or table variable>  

-   FROM \<natively compiled inline TVF>  

-   LEFT OUTER JOIN, RIGHT OUTER JOIN, CROSS JOIN and INNER JOIN.
    - **Applies to:** SQL Server 2016 (13.x).
      Beginning with SQL Server 2016 (13.x), JOINS are now supported in natively compiled modules.

-   Subqueries `[AS] table_alias`. For more information, see [FROM &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/queries/from-transact-sql). 
    - **Applies to:** SQL Server 2016 (13.x).
      Beginning with SQL Server 2016 (13.x), Subqueries are now supported in natively compiled modules.

WHERE clause:  

-   Filter predicate IS [NOT] NULL  

-   AND, BETWEEN  
-   OR, NOT, IN, EXISTS
    - **Applies to:** SQL Server 2016 (13.x).
      Beginning with SQL Server 2016 (13.x), OR/NOT/IN/EXISTS operators are now supported in natively compiled modules.

[GROUP BY](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-group-by-transact-sql) clause:

- Aggregate functions AVG, COUNT, COUNT_BIG, MIN, MAX, and SUM.  

- MIN and MAX are not supported for types nvarchar, char, varchar, varchar, varbinary, and binary.  

[ORDER BY](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-order-by-clause-transact-sql) clause:

- There is no support for **DISTINCT** in the **ORDER BY** clause.

- Is supported with [GROUP BY &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-group-by-transact-sql) if an expression in the ORDER BY list appears verbatim in the GROUP BY list.
  - For example, GROUP BY a + b ORDER BY a + b is supported, but GROUP BY a, b ORDER BY a + b is not.  

HAVING clause:

- Is subject to the same expression limitations as the WHERE clause.

#### ORDER BY and TOP are supported in natively compiled modules, with some restrictions

- There is no support for **WITH TIES** or **PERCENT** in the **TOP** clause.

- There is no support for **DISTINCT** in the **ORDER BY** clause.  

- **TOP** combined with **ORDER BY** does not support more than 8,192 when using a constant in the **TOP** clause.
  - This limit may be lowered in case the query contains joins or aggregate functions. (For example, with one join (two tables), the limit is 4,096 rows. With two joins (three tables), the limit is 2,730 rows.)  
  - You can obtain results greater than 8,192 by storing the number of rows in a variable:  

```sql
DECLARE @v INT = 9000;
SELECT TOP (@v) ... FROM ... ORDER BY ...
```

However, a constant in the **TOP** clause results in better performance compared to using a variable.  

These restrictions on natively compiled Transact-SQL do not apply to interpreted Transact-SQL access on memory-optimized tables.

## Data Modification

The following DML statements are supported.  

-   INSERT VALUES (one row per statement) and INSERT ... SELECT  

-   UPDATE  

-   DELETE  

-   WHERE is supported with UPDATE and DELETE statements.
