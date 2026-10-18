---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/native_compilation_of_tables_and_stored_proce"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/native-compilation-of-tables-and-stored-procedures"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Native compilation of tables and stored procedures

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/native-compilation-of-tables-and-stored-procedures)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how in-memory OLTP can compile memory-optimized tables and stored procedures that access memory-optimized tables into native code to enhance performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/native-compilation-of-tables-and-stored-procedures](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/native-compilation-of-tables-and-stored-procedures); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

In-memory online transaction processing (OLTP) uses native compilation to provide faster data access and more efficient query execution than interpreted (traditional) Transact-SQL. Native compilation of tables and stored procedures produces [dynamic link libraries](https://learn.microsoft.com/en-us/troubleshoot/windows-client/setup-upgrade-and-drivers/dynamic-link-library) (DLLs).

The SQL Server Database Engine can natively compile memory-optimized tables, stored procedures that access memory-optimized tables, and memory-optimized table types. For more information, see [Faster temp table and table variable by using memory optimization](<../faster_temp_table_and_table_variable_by_using/_index.md>).

In-memory OLTP compiles memory-optimized tables when you create them, and natively compiles stored procedures into native DLLs when they're loaded. In addition, DLLs are recompiled after a database or server restart. The database stores the information necessary to recreate the DLLs in metadata. The DLLs aren't part of the database, though they're associated with the database. For example, the DLLs aren't included in database backups.

> **Note**
> Memory-optimized tables are recompiled after a server restarts. To speed up database recovery, the server doesn't recompile natively compiled stored procedures during the restart itself. Instead, it compiles them at the time of first execution. As a result of this deferred compilation, natively compiled stored procedures only appear when calling [sys.dm_os_loaded_modules](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-os-loaded-modules-transact-sql) after first execution.

## Sections (read in order)

1. [Maintenance of in-memory OLTP DLLs](<01_Maintenance_of_in_memory_OLTP_DLLs.md>)
2. [Native compilation of tables](<02_Native_compilation_of_tables.md>)
3. [Native compilation of stored procedures](<03_Native_compilation_of_stored_proce.md>)
4. [Security considerations for native compilation](<04_Security_considerations_for_native.md>)
