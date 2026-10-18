---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/survey_of_initial_areas_in_in_memory_oltp/04_4_Create_a_memory_optimized_table"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Survey of Initial Areas in In-Memory OLTP - 4. Create a memory-optimized table

[← 3. Create an optimized FILEGROUP](<03_3_Create_an_optimized_FILEGROUP.md>) · [5. Create a natively compiled stored procedure (native proc) →](<05_5_Create_a_natively_compiled_store.md>) · section 4/11 of [Survey of Initial Areas in In-Memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Learn the basics of the In-Memory OLTP performance features of SQL Server and Azure SQL Database with quick explanations and core code samples for developers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The crucial Transact-SQL keyword is the keyword MEMORY_OPTIMIZED.  
  
  
  
```sql
CREATE TABLE dbo.SalesOrder
    (
        SalesOrderId   integer   not null   IDENTITY
            PRIMARY KEY NONCLUSTERED,
        CustomerId   integer    not null,
        OrderDate    datetime   not null
    )
        WITH
            (MEMORY_OPTIMIZED = ON,
            DURABILITY = SCHEMA_AND_DATA);
```
  
  
  
Transact-SQL INSERT and SELECT statements against a memory-optimized table are the same as for a regular table.  
  
#### ALTER TABLE for Memory-Optimized tables  
  
ALTER TABLE...ADD/DROP can add or remove a column from a memory-optimized table, or an index.  
  
- CREATE INDEX and DROP INDEX cannot be run against a memory-optimized table, use ALTER TABLE ... ADD/DROP INDEX instead.  
- For details see [Altering Memory-Optimized Tables](<../altering_memory_optimized_tables.md>).  
  
  
#### Plan your memory-optimized tables and indexes  
  
  
- [Indexes for Memory-Optimized Tables](<../../../02_Indexing/Memory_Optimized_Indexes/indexes_for_memory_optimized_tables/_index.md>)  
- [Transact-SQL Constructs Not Supported by In-Memory OLTP](<../transact_sql_constructs_not_supported_by_in_m/_index.md>)  
  
  
  
<a name="create-a-natively-compiled-stored-procedure-native-proc-29u"></a>
