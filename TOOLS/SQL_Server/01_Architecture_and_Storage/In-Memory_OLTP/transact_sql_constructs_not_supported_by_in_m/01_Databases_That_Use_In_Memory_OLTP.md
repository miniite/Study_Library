---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/transact_sql_constructs_not_supported_by_in_m/01_Databases_That_Use_In_Memory_OLTP"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transact-SQL Constructs Not Supported by In-Memory OLTP - Databases That Use In-Memory OLTP

[← overview](<_index.md>) · [Memory-Optimized Tables →](<02_Memory_Optimized_Tables.md>) · section 1/5 of [Transact-SQL Constructs Not Supported by In-Memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn which Transact-SQL features are not supported for memory-optimized tables, natively compiled stored procedures, and user-defined functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the Transact-SQL features that are not supported, and the keywords that can appear in the message text of an error involving an In-Memory OLTP database. The table also lists the resolution for the error.  
  
|Type|Name|Resolution|  
|----------|----------|----------------|  
|Option|AUTO_CLOSE|The database option AUTO_CLOSE=ON is not supported with databases that have a MEMORY_OPTIMIZED_DATA filegroup.|  
|Option|ATTACH_REBUILD_LOG|The CREATE database option ATTACH_REBUILD_LOG is not supported with databases that have a MEMORY_OPTIMIZED_DATA filegroup.|  
|Feature|DATABASE SNAPSHOT|Creating database snapshots is not supported with databases that have a MEMORY_OPTIMIZED_DATA filegroup.|  
|Feature|Replication using the sync_method 'database snapshot' or 'database snapshot character'|Replication using the sync_method 'database snapshot' or 'database snapshot character' is not supported with databases that have a MEMORY_OPTIMIZED_DATA filegroup.|  
|Feature|DBCC CHECKDB<br /><br /> DBCC CHECKTABLE|DBCC CHECKDB skips the memory-optimized tables in the database.<br /><br /> DBCC CHECKTABLE will fail for memory-optimized tables.|
