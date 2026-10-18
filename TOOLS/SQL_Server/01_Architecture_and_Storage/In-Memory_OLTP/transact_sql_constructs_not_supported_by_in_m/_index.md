---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/transact_sql_constructs_not_supported_by_in_m"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transact-SQL Constructs Not Supported by In-Memory OLTP

**Learn page, split into 5 sections** · `error-reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn which Transact-SQL features are not supported for memory-optimized tables, natively compiled stored procedures, and user-defined functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  Memory-optimized tables, natively compiled stored procedures, and user-defined functions do not support the full Transact-SQL surface area that is supported by disk-based tables, interpreted Transact-SQL stored procedures, and user-defined functions. When attempting to use one of the unsupported features, the server returns an error.  
  
 The error message text mentions the type of Transact-SQL statement (feature, operation, option, for example) and well as the name of the feature or Transact-SQL keyword. Most unsupported features will return error 10794, with the error message text indicating the unsupported feature. The following tables list the Transact-SQL features and keywords that can appear in the error message text, as well as the corrective action to resolve the error.  
  
 For more information on supported features with memory-optimized tables and natively compiled stored procedures, see:  
  
-   [Migration Issues for Natively Compiled Stored Procedures](<../a_guide_to_query_processing_for_memory_optimi/_index.md>)  
  
-   [Transact-SQL Support for In-Memory OLTP](<../transact_sql_support_for_in_memory_oltp.md>)  
  
-   [Unsupported SQL Server Features for In-Memory OLTP](<../unsupported_sql_server_features_for_in_memory.md>)  
  
-   [Natively Compiled Stored Procedures](<../a_guide_to_query_processing_for_memory_optimi/_index.md>)

## Sections (read in order)

1. [Databases That Use In-Memory OLTP](<01_Databases_That_Use_In_Memory_OLTP.md>)
2. [Memory-Optimized Tables](<02_Memory_Optimized_Tables.md>)
3. [Indexes on Memory-Optimized Tables](<03_Indexes_on_Memory_Optimized_Tables.md>)
4. [Natively Compiled Stored Procedures and User-Defined Functions](<04_Natively_Compiled_Stored_Procedure.md>)
5. [Transactions that Access Memory-Optimized Tables](<05_Transactions_that_Access_Memory_Op.md>)
