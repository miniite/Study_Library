---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/survey_of_initial_areas_in_in_memory_oltp/02_Features_of_In_Memory_OLTP"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Survey of Initial Areas in In-Memory OLTP - Features of In-Memory OLTP

[← Benefits of In-Memory Features](<01_Benefits_of_In_Memory_Features.md>) · [3. Create an optimized FILEGROUP →](<03_3_Create_an_optimized_FILEGROUP.md>) · section 2/11 of [Survey of Initial Areas in In-Memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - Learn the basics of the In-Memory OLTP performance features of SQL Server and Azure SQL Database with quick explanations and core code samples for developers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Let's look at the main features of In-Memory OLTP.  
  
  
#### Memory-optimized tables  
  
The T-SQL keyword MEMORY_OPTIMIZED, on the CREATE TABLE statement, is how a table is created to exist in active memory, instead of on disk.  
  
  
A [Memory-optimized tables](<../sample_database_for_in_memory_oltp/_index.md>) has one representation of itself in active memory, and secondary copy on the disk.  
  
- The disk copy is for routine recovery after a shutdown-then-restart of the server or database. This memory-plus-disk duality is completely hidden from you and your code.  
  
  
#### Natively compiled modules  
  
The T-SQL keyword NATIVE_COMPILATION, on the CREATE PROCEDURE statement, is how a natively compiled stored procedure is created. The T-SQL statements are compiled to machine code on first use of the native proc each time the database is cycled online. The T-SQL instructions no longer endure slow interpretation of every instruction.  
  
- We have seen native compilation result in durations that are 1/100th of the interpreted duration.  
  
  
A native module can reference memory-optimized tables only, and it cannot reference disk-based tables.  
  
There are three types of natively compiled modules:  
  
- [Natively compiled stored procedures](<../a_guide_to_query_processing_for_memory_optimi/_index.md>).  
- Natively compiled user-defined functions (UDFs), which are scalar.  
- Natively compiled triggers.  
  
  
#### Availability in Azure SQL Database  
  
In-Memory OLTP and Columnstore are available in Azure SQL Database. For details see [Optimize Performance using In-Memory Technologies in SQL Database](https://learn.microsoft.com/en-us/azure/sql-database/sql-database-in-memory).
  
  
<a name="ensure-compatibility-level-gteq-130-99c"></a>

## 1. Ensure compatibility level >= 130

This section begins a sequence of numbered sections that together demonstrate the Transact-SQL syntax you can use to implement In-Memory OLTP features.  
  
  
First, it is important that your database be set to a compatibility level of at least 130. Next is the T-SQL code to view the current compatibility level that your current database is set to.  
  
```sql
SELECT d.compatibility_level
    FROM sys.databases as d
    WHERE d.name = Db_Name();
```
  
  
  
Next is the T-SQL code to update the level, if necessary.  
  
  
  
```sql
ALTER DATABASE CURRENT
    SET COMPATIBILITY_LEVEL = 130;
```
  
  
  
<a name="elevate-to-snapshot-26n"></a>

## 2. Elevate to SNAPSHOT

When a transaction involves both a disk-based table and a memory-optimized table, we call that a *cross-container transaction*. In such a transaction it is essential that the memory-optimized portion of the transaction operate at the transaction isolation level named SNAPSHOT.  
  
To reliably enforce this level for memory-optimized tables in a cross-container transaction, [alter your database setting](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options) by executing the following T-SQL.  
  
  
  
```sql
ALTER DATABASE CURRENT
    SET MEMORY_OPTIMIZED_ELEVATE_TO_SNAPSHOT = ON;
```
  
  
  
<a name="create-an-optimized-filegroup-24r"></a>
