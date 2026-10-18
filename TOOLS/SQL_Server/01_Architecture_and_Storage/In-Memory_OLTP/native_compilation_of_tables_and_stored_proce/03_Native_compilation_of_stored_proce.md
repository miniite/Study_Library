---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/native_compilation_of_tables_and_stored_proce/03_Native_compilation_of_stored_proce"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/native-compilation-of-tables-and-stored-procedures"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Native compilation of tables and stored procedures - Native compilation of stored procedures

[← Native compilation of tables](<02_Native_compilation_of_tables.md>) · [Security considerations for native compilation →](<04_Security_considerations_for_native.md>) · section 3/4 of [Native compilation of tables and stored procedures](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how in-memory OLTP can compile memory-optimized tables and stored procedures that access memory-optimized tables into native code to enhance performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/native-compilation-of-tables-and-stored-procedures](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/native-compilation-of-tables-and-stored-procedures); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Mark stored procedures with `NATIVE_COMPILATION` to natively compile them. Transact-SQL statements in the procedure are all compiled to native code for efficient execution of performance-critical business logic.

For more information about natively compiled stored procedures, see [A Guide to Query Processing for Memory-Optimized Tables](<../a_guide_to_query_processing_for_memory_optimi/_index.md>).

The following sample stored procedure inserts rows in the table `t1` from the previous example:

```sql
CREATE PROCEDURE dbo.native_sp
WITH NATIVE_COMPILATION, SCHEMABINDING, EXECUTE AS OWNER
AS
BEGIN ATOMIC
WITH (TRANSACTION ISOLATION LEVEL = SNAPSHOT, LANGUAGE = N'us_english')
    DECLARE @i AS INT = 1000000;

    WHILE @i > 0
        BEGIN
            INSERT dbo.t1
            VALUES (@i, @i + 1);

            SET @i -= 1;

        END
END;
GO

EXECUTE dbo.native_sp;
GO

-- Reset.
DELETE dbo.t1;
GO
```

The DLL for `native_sp` can interact directly with the DLL for `t1`, and with the in-memory OLTP storage engine, to insert the rows as fast as possible. The query optimizer creates an efficient execution plan for each of the queries in the stored procedure.

Natively compiled stored procedures aren't automatically recompiled if the data in the table changes. For more information on maintaining statistics and stored procedures with in-memory OLTP, see [Statistics for Memory-Optimized Tables](<../statistics_for_memory_optimized_tables.md>).
