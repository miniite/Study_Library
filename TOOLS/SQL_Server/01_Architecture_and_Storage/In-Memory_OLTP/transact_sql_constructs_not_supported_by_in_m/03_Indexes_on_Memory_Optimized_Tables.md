---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/transact_sql_constructs_not_supported_by_in_m/03_Indexes_on_Memory_Optimized_Tables"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transact-SQL Constructs Not Supported by In-Memory OLTP - Indexes on Memory-Optimized Tables

[← Memory-Optimized Tables](<02_Memory_Optimized_Tables.md>) · [Natively Compiled Stored Procedures and User-Defined Functions →](<04_Natively_Compiled_Stored_Procedure.md>) · section 3/5 of [Transact-SQL Constructs Not Supported by In-Memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn which Transact-SQL features are not supported for memory-optimized tables, natively compiled stored procedures, and user-defined functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the Transact-SQL features and keywords that can appear in the message text of an error involving an index on a memory-optimized table, as well as the corrective action to resolve the error.  
  
|Type|Name|Resolution|  
|----------|----------|----------------|  
|Feature|Filtered index|Filtered indexes are not supported with memory-optimized tables. Omit the **WHERE** clause from the index specification.|  
|Feature|Included columns|Specifying included columns is not necessary for memory-optimized tables. All columns of the memory-optimized table are implicitly included in every memory-optimized index.|  
|Operation|DROP INDEX|Dropping indexes on memory-optimized tables is not supported. You can delete indexes using ALTER TABLE.<br /><br /> For more information, see [Altering Memory-Optimized Tables](<../altering_memory_optimized_tables.md>).|  
|Index option|*Index option*|Only one index option is supported - BUCKET_COUNT for HASH indexes.|

## Nonclustered Hash Indexes

The following table lists the Transact-SQL features and keywords that can appear in the message text of an error involving a nonclustered hash index, as well as the corrective action to resolve the error.  
  
|Type|Name|Resolution|  
|----------|----------|----------------|  
|Option|ASC/DESC|Nonclustered hash indexes are not ordered. Remove the keywords **ASC** and **DESC** from the index key specification.|
