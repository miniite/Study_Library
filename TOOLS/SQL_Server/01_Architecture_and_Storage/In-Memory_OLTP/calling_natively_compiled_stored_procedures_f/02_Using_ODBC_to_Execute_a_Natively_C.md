---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/calling_natively_compiled_stored_procedures_f/02_Using_ODBC_to_Execute_a_Natively_C"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/calling-natively-compiled-stored-procedures-from-data-access-applications"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Calling Natively Compiled Stored Procedures from Data Access Applications - Using ODBC to Execute a Natively Compiled Stored Procedure

[← Guidance points](<01_Guidance_points.md>) · [Preliminary Transact-SQL →](<03_Preliminary_Transact_SQL.md>) · section 2/4 of [Calling Natively Compiled Stored Procedures from Data Access Applications](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Find guidance for calling natively compiled stored procedures from data access applications, with an example that uses the SQL Server Native Client ODBC driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/calling-natively-compiled-stored-procedures-from-data-access-applications](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/calling-natively-compiled-stored-procedures-from-data-access-applications); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This sample shows how to bind parameters and execute stored procedures using the SQL Server Native Client ODBC driver. The sample compiles to a console application that inserts a single order using direct execution, and inserts the order details using prepared execution.

To run this sample:

1. Create a sample database with a memory-optimized data filegroup. For information on how to create a database with a memory-optimized data filegroup, see [Creating a Memory-Optimized Table and a Natively Compiled Stored Procedure](<../creating_a_memory_optimized_table_and_a_nativ/_index.md>).

2. Create an ODBC data source called PrepExecSample that points to the database. Use the SQL Server Native Client driver. You could also modify the sample and use the [Microsoft ODBC Driver for SQL Server](https://learn.microsoft.com/en-us/sql/connect/odbc/windows/microsoft-odbc-driver-for-sql-server-on-windows).

3. Run the Transact-SQL script (below) on the sample database.

4. Compile and run the sample.

5. Verify successful execution of the program by querying the contents of the tables:

    ```sql
    SELECT * FROM dbo.Ord;
    ```

    ```sql
    SELECT * FROM dbo.Item;
    ```
