---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/creating_a_memory_optimized_table_and_a_nativ/01_Background_on_In_Memory_objects"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/creating-a-memory-optimized-table-and-a-natively-compiled-stored-procedure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Creating a Memory-Optimized Table and a Natively Compiled Stored Procedure - Background on In-Memory objects

[← overview](<_index.md>) · [Code example in T-SQL →](<02_Code_example_in_T_SQL.md>) · section 1/2 of [Creating a Memory-Optimized Table and a Natively Compiled Stored Procedure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - This sample introduces you to the syntax for In-Memory OLTP to create a memory-optimized table and a natively compiled stored procedure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/creating-a-memory-optimized-table-and-a-natively-compiled-stored-procedure](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/creating-a-memory-optimized-table-and-a-natively-compiled-stored-procedure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For information on how to use SQL Server Management Studio to create memory-optimized tables, see [SQL Server Management Studio Support for In-Memory OLTP](<../sql_server_management_studio_support_for_in_m/_index.md>).  

### Natively compiled stored procedures

Natively compiled stored procedures are Transact-SQL stored procedures compiled to native code, and that access memory-optimized tables. Natively compiled stored procedures allow for efficient execution of the queries and business logic in the stored procedure. For more details about the native compilation process, see [Native Compilation of Tables and Stored Procedures](<../native_compilation_of_tables_and_stored_proce/_index.md>). For more information about migrating disk-based stored procedures to natively compiled stored procedures, see [Migration Issues for Natively Compiled Stored Procedures](<../a_guide_to_query_processing_for_memory_optimi/_index.md>).

> **Note**
> One difference between interpreted (disk-based) stored procedures and natively compiled stored procedures is that an interpreted stored procedure is compiled at first execution, whereas a natively compiled stored procedure is compiled when it is created. With natively compiled stored procedures, many error conditions can be detected at create time and will cause creation of the natively compiled stored procedure to fail (such as arithmetic overflow, type conversion, and some divide-by-zero conditions). With interpreted stored procedures, these error conditions typically do not cause a failure when the stored procedure is created, but all executions will fail.
