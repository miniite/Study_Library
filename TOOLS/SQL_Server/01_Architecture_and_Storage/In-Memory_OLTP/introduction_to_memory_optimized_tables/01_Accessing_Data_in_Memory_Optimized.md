---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/introduction_to_memory_optimized_tables/01_Accessing_Data_in_Memory_Optimized"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/introduction-to-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Introduction to Memory-Optimized Tables - Accessing Data in Memory-Optimized Tables

[← overview](<_index.md>) · [Performance and Scalability →](<02_Performance_and_Scalability.md>) · section 1/3 of [Introduction to Memory-Optimized Tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn about memory-optimized tables, which are durable and support transactions that are atomic, consistent, isolated, and durable.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/introduction-to-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/introduction-to-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Memory-optimized tables can be accessed most efficiently from natively compiled stored procedures ([Natively Compiled Stored Procedures](<../a_guide_to_query_processing_for_memory_optimi/_index.md>)). Memory-optimized tables can also be accessed with (traditional) interpreted Transact-SQL. Interpreted Transact-SQL refers to accessing memory-optimized tables without a natively compiled stored procedure. Some examples of interpreted Transact-SQL access include accessing a memory-optimized table from a DML trigger, ad hoc Transact-SQL batch, view, and table-valued function.  

 The following table summarizes native and interpreted Transact-SQL access for various objects.  
  
|Feature|Access Using a Natively Compiled Stored Procedure|Interpreted Transact-SQL Access|CLR Access|  
|-------------|-------------------------------------------------------|-------------------------------------------|----------------|  
|Memory-optimized table|Yes|Yes|No<sup>1</sup>|  
|Memory-optimized table type|Yes|Yes|No|  
|Natively compiled stored procedure|Nesting of natively compiled stored procedures is now supported. You can use the EXECUTE syntax inside the stored procedures, as long as the referenced procedure is also natively compiled.|Yes|No*|  

<sup>1</sup>You can't access a memory-optimized table or natively compiled stored procedure from the context connection (the connection from SQL Server when executing a CLR module). You can, however, create and open another connection from which you can access memory-optimized tables and natively compiled stored procedures.  

Sensitive data in memory-optimized tables can be protected by using [Always Encrypted](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine). The following limitations apply:

- When using [Always Encrypted with secure enclaves](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-enclaves), the use of enclave-enabled keys for columns in memory-optimized tables isn't supported. This means that in-place encryption can't be used, and the initial encryption is done on the client.
- Always Encrypted isn't supported for any column in a memory-optimized table when the table is referenced in a natively compiled module.
