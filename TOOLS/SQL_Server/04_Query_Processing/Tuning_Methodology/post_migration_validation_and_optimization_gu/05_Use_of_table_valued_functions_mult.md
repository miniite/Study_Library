---
id: "TOOLS/SQL_Server/04_Query_Processing/Tuning_Methodology/post_migration_validation_and_optimization_gu/05_Use_of_table_valued_functions_mult"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Tuning_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/post-migration-validation-and-optimization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Post-migration validation and optimization guide - Use of table valued functions (multi-statement vs inline)

[← Inability to use predicates to filter data](<04_Inability_to_use_predicates_to_fil.md>) · [Related content →](<06_Related_content.md>) · section 5/6 of [Post-migration validation and optimization guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn about the post-migration validation and optimization steps in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/post-migration-validation-and-optimization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/post-migration-validation-and-optimization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** Foreign platform (such as Oracle, DB2, MySQL, and Sybase) and SQL Server to SQL Server migration.

> **Note**
> For SQL Server to SQL Server migrations, if this issue existed in the source SQL Server, migrating to a newer version of SQL Server as-is doesn't address this scenario.

Table Valued Functions return a table data type that can be an alternative to views. While views are limited to a single `SELECT` statement, user-defined functions can contain additional statements that allow more logic than is possible in views.

Since the output table of a multi-statement table valued function (MSTVF) isn't created at compile time, the SQL Server Query Optimizer relies on heuristics, and not actual statistics, to determine row estimations.

Even if indexes are added to the base tables, this isn't going to help.

For MSTVFs, SQL Server uses a fixed estimation of 1 for the number of rows expected to be returned by an MSTVF (starting with SQL Server 2014 (12.x) that fixed estimation is 100 rows).

### Steps to resolve

1. If the MSTVF is single statement only, convert to an inline table valued function.

   ```sql
   CREATE FUNCTION dbo.tfnGetRecentAddress (@ID INT)
   RETURNS
       @tblAddress TABLE ([Address] VARCHAR (60) NOT NULL)
   AS
   BEGIN
       INSERT INTO @tblAddress ([Address])
       SELECT TOP 1 [AddressLine1]
       FROM [Person].[Address]
       WHERE AddressID = @ID
       ORDER BY [ModifiedDate] DESC;
       RETURN;
   END
   ```

   The inline format example is displayed next.

   ```sql
   CREATE FUNCTION dbo.tfnGetRecentAddress_inline
   (@ID INT)
   RETURNS TABLE
   AS
   RETURN
       (SELECT TOP 1 [AddressLine1] AS [Address]
        FROM [Person].[Address]
        WHERE AddressID = @ID
        ORDER BY [ModifiedDate] DESC)
   ```

1. If more complex, consider using intermediate results stored in Memory-Optimized tables or temporary tables.
