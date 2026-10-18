---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/supported_features_for_natively_compiled_t_sq/04_Limitations_on_Sorting"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-features-for-natively-compiled-t-sql-modules"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported Features for Natively Compiled T-SQL Modules - Limitations on Sorting

[← Built-in Functions in Natively Compiled Modules](<03_Built_in_Functions_in_Natively_Com.md>) · [overview ↑](<_index.md>) · section 4/4 of [Supported Features for Natively Compiled T-SQL Modules](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn about T-SQL surface area and supported features in the body of natively compiled T-SQL modules, like stored procedures and scalar user-defined functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-features-for-natively-compiled-t-sql-modules](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-features-for-natively-compiled-t-sql-modules); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can sort greater than 8,000 rows in a query that uses [TOP &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/queries/top-transact-sql) and an [ORDER BY Clause &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-order-by-clause-transact-sql). However, without [ORDER BY Clause &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-order-by-clause-transact-sql), [TOP &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/queries/top-transact-sql) can sort up to 8,000 rows (fewer rows if there are joins).  

 If your query uses both the [TOP &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/queries/top-transact-sql) operator and an [ORDER BY Clause &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-order-by-clause-transact-sql), you can specify up to 8192 rows for the TOP operator. If you specify more than 8192 rows you get the error message: **Msg 41398, Level 16, State 1, Procedure *\<procedureName>*, Line *\<lineNumber>* The TOP operator can return a maximum of 8192 rows; *\<number>* was requested.**  

 If you do not have a TOP clause, you can sort any number of rows with ORDER BY.  

 If you do not use an ORDER BY clause, you can use any integer value with the TOP operator.  

 Example with TOP N = 8192: Compiles  

```sql  
CREATE PROCEDURE testTop  
WITH EXECUTE AS OWNER, SCHEMABINDING, NATIVE_COMPILATION  
  AS  
  BEGIN ATOMIC WITH (TRANSACTION ISOLATION LEVEL = SNAPSHOT, LANGUAGE = N'us_english')  
    SELECT TOP 8192 ShoppingCartId, CreatedDate, TotalPrice FROM dbo.ShoppingCart  
    ORDER BY ShoppingCartId DESC  
  END;  
GO  
```

 Example with TOP N > 8192: Fails to compile.  

```sql  
CREATE PROCEDURE testTop  
WITH EXECUTE AS OWNER, SCHEMABINDING, NATIVE_COMPILATION  
  AS  
  BEGIN ATOMIC WITH (TRANSACTION ISOLATION LEVEL = SNAPSHOT, LANGUAGE = N'us_english')  
    SELECT TOP 8193 ShoppingCartId, CreatedDate, TotalPrice FROM dbo.ShoppingCart  
    ORDER BY ShoppingCartId DESC  
  END;  
GO  
```

 The 8192 row limitation only applies to `TOP N` where `N` is a constant, as in the preceding examples.  If you need `N` greater than 8192 you can assign the value to a variable and use that variable with `TOP`.  

 Example using a variable: Compiles  

```sql  
CREATE PROCEDURE testTop  
WITH EXECUTE AS OWNER, SCHEMABINDING, NATIVE_COMPILATION  
  AS  
  BEGIN ATOMIC WITH (TRANSACTION ISOLATION LEVEL = SNAPSHOT, LANGUAGE = N'us_english')  
    DECLARE @v int = 8193   
    SELECT TOP (@v) ShoppingCartId, CreatedDate, TotalPrice FROM dbo.ShoppingCart  
    ORDER BY ShoppingCartId DESC  
  END;  
GO  
```

 **Limitations on rows returned:** There are two cases where that can potentially reduce the number of rows that can be returned by the TOP operator:  

-   Using JOINs in the query.  The influence of JOINs on the limitation depends on the query plan.  

-   Using aggregate functions or references to aggregate functions in the ORDER BY clause.  

 The formula to calculate a worst case maximum supported N in TOP N is: `N = floor ( 65536 / number_of_tables * 8 + total_size+of+aggs )`.

## Related content

- [A Guide to Query Processing for Memory-Optimized Tables](<../a_guide_to_query_processing_for_memory_optimi/_index.md>)
