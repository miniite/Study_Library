---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/native_compilation_of_tables_and_stored_proce/02_Native_compilation_of_tables"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/native-compilation-of-tables-and-stored-procedures"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Native compilation of tables and stored procedures - Native compilation of tables

[← Maintenance of in-memory OLTP DLLs](<01_Maintenance_of_in_memory_OLTP_DLLs.md>) · [Native compilation of stored procedures →](<03_Native_compilation_of_stored_proce.md>) · section 2/4 of [Native compilation of tables and stored procedures](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how in-memory OLTP can compile memory-optimized tables and stored procedures that access memory-optimized tables into native code to enhance performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/native-compilation-of-tables-and-stored-procedures](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/native-compilation-of-tables-and-stored-procedures); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a memory-optimized table using the `CREATE TABLE` statement, the table information is written to the database metadata, and the table and index structures are created in memory. The table is then compiled to a DLL.

The following sample script creates a database and a memory-optimized table. Make sure you set the `FILENAME` path to where your `DATA` subdirectory is.

```sql
USE master;
GO

CREATE DATABASE DbMemOpt3;
GO

ALTER DATABASE DbMemOpt3
ADD FILEGROUP DbMemOpt3_mod_memopt_1_fg
    CONTAINS MEMORY_OPTIMIZED_DATA;
GO

-- Change the FILENAME path to where your DATA subdirectory is located,
-- keeping only the trailing portion '\DATA\DbMemOpt3_mod_memopt_1_fn'.
ALTER DATABASE DbMemOpt3
ADD FILE (
    NAME = 'DbMemOpt3_mod_memopt_1_name',
    FILENAME = 'C:\DATA\DbMemOpt3_mod_memopt_1_fn'
)
TO FILEGROUP DbMemOpt3_mod_memopt_1_fg;
GO

USE DbMemOpt3;
GO

CREATE TABLE dbo.t1
(
    c1 INT NOT NULL PRIMARY KEY NONCLUSTERED,
    c2 INT
)
WITH (MEMORY_OPTIMIZED = ON);
GO

-- Retrieve the path of the DLL for table t1.
DECLARE @moduleName AS NVARCHAR (256);

SET @moduleName = ('%xtp_t_'
    + CAST (db_id() AS NVARCHAR (16))
    + '_' + CAST (object_id('dbo.t1') AS NVARCHAR (16))
    + '%.dll');

-- Search for the name: mod1.name LIKE '%xtp_t_8_565577053%.dll'
PRINT @moduleName;

SELECT mod1.name,
       mod1.description
FROM sys.dm_os_loaded_modules AS mod1
WHERE mod1.name LIKE @moduleName
ORDER BY mod1.name;
GO

-- Clean up.
-- DROP DATABASE DbMemOpt3;
-- GO
```

Creating the table also creates the table DLL and loads the DLL in memory. The DMV query immediately after the `CREATE TABLE` statement retrieves the path of the table DLL.

The table DLL understands the index structures and row format of the table. The Database Engine uses the DLL for traversing indexes, retrieving rows, and storing the contents of the rows.
