---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/transact_sql_constructs_not_supported_by_in_m/02_Memory_Optimized_Tables"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transact-SQL Constructs Not Supported by In-Memory OLTP - Memory-Optimized Tables

[← Databases That Use In-Memory OLTP](<01_Databases_That_Use_In_Memory_OLTP.md>) · [Indexes on Memory-Optimized Tables →](<03_Indexes_on_Memory_Optimized_Tables.md>) · section 2/5 of [Transact-SQL Constructs Not Supported by In-Memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn which Transact-SQL features are not supported for memory-optimized tables, natively compiled stored procedures, and user-defined functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the Transact-SQL features that are not supported, and the keywords that can appear in the message text of an error involving a memory-optimized table. The table also lists the resolution for the error.  
  
|Type|Name|Resolution|  
|----------|----------|----------------|  
|Feature|ON|Memory-optimized tables cannot be placed on a filegroup or partition scheme. Remove the ON clause from the **CREATE TABLE** statement.<br /><br /> All memory optimized tables are mapped to memory-optimized filegroup.|  
|Data type|*Data type name*|The indicated data type is not supported. Replace the type with one of the supported data types. For more information, see [Supported Data Types for In-Memory OLTP](<../supported_data_types_for_in_memory_oltp.md>).|  
|Feature|Computed columns|**Applies to:** SQL Server 2014 (12.x) and SQL Server 2016 (13.x)<br/>Computed columns are not supported for memory-optimized tables. Remove the computed columns from the **CREATE TABLE** statement.<br/><br/>Azure SQL Database and SQL Server starting SQL Server 2017 (14.x) do support computed columns in memory-optimized tables and indexes.|  
|Feature|Replication|Replication is not supported with memory-optimized tables.|  
|Feature|FILESTREAM|FILESTREAM storage is not supported columns of memory-optimized tables. Remove the **FILESTREAM** keyword from the column definition.|  
|Feature|SPARSE|Columns of memory-optimized tables cannot be defined as SPARSE. Remove the **SPARSE** keyword from the column definition.|  
|Feature|ROWGUIDCOL|The option ROWGUIDCOL is not supported for columns of memory-optimized tables. Remove the **ROWGUIDCOL** keyword from the column definition.|  
|Feature|FOREIGN KEY|**Applies to:** Azure SQL Database and SQL Server starting SQL Server 2016 (13.x)<br/>For memory-optimized tables, FOREIGN KEY constraints are only supported for foreign keys referencing primary keys of other memory-optimized tables. Remove the constraint from the table definition if the foreign key references a unique constraint.<br/><br/>In SQL Server 2014 (12.x), FOREIGN KEY constraints are not supported with memory-optimized tables.|  
|Feature|clustered index|Specify a nonclustered index. In the case of a primary key index be sure to specify **PRIMARY KEY NONCLUSTERED**.|  
|Feature|DDL inside transactions|Memory-optimized tables and natively compiled stored procedures cannot be created or dropped in the context of a user transaction. Do not start a transaction and ensure the session setting IMPLICIT_TRANSACTIONS is OFF before executing the CREATE or DROP statement.|  
|Feature|DDL triggers|Memory-optimized tables and natively compiled stored procedures cannot be created or dropped if there is a server or database trigger for that DDL operation. Remove the server and database triggers on CREATE/DROP TABLE and CREATE/DROP PROCEDURE.|  
|Feature|EVENT NOTIFICATION|Memory-optimized tables and natively compiled stored procedures cannot be created or dropped if there is a server or database event notification for that DDL operation. Remove the server and database event notifications on CREATE TABLE or DROP TABLE and CREATE PROCEDURE or DROP PROCEDURE.|  
|Feature|FileTable|Memory-optimized tables cannot be created as file tables. Remove the argument **AS FileTable** from the **CREATE TABLE** statement|  
|Operation|Update of primary key columns|Primary key columns in memory-optimized tables and table types cannot be updated. If the primary key needs to be updated, delete the old row and insert the new row with the updated primary key.|  
|Operation|CREATE INDEX|Indexes on memory-optimized tables must be specified inline with the **CREATE TABLE** statement, or with the **ALTER TABLE** statement.|  
|Operation|CREATE FULLTEXT INDEX|Fulltext indexes are not supported for memory-optimized tables.|  
|Operation|schema change|Memory-optimized tables and natively compiled stored procedures do not support certain schema changes:<br/> Azure SQL Database and SQL Server starting SQL Server 2017 (14.x): ALTER TABLE, ALTER PROCEDURE, and sp_rename operations are supported. Other schema changes, for example adding extended properties, are not supported.<br/><br/>SQL Server 2016 (13.x): ALTER TABLE and ALTER PROCEDURE operations are supported. Other schema changes, including sp_rename, are not supported.<br/><br/>SQL Server 2014 (12.x): schema changes are not supported. To change the definition of a memory-optimized table or natively compiled stored procedure, first drop the object and then recreate it with the desired definition.| 
|Operation|TRUNCATE TABLE|The TRUNCATE operation is not supported for memory-optimized tables. To remove all rows from a table, delete all rows using **DELETE FROM** _table_ or drop and recreate the table.|  
|Operation|ALTER AUTHORIZATION|Changing the owner of an existing memory-optimized table or natively compiled stored procedure is not supported. Drop and recreate the table or procedure to change ownership.|  
|Operation|ALTER SCHEMA|Transferring an existing table or natively compiled stored procedure to another schema is not supported. Drop and recreate the object to transfer between schemas.|  
|Operation|DBCC CHECKTABLE|DBCC CHECKTABLE are not supported with memory-optimized tables. To verify the integrity of the on-disk checkpoint files, perform a backup of the MEMORY_OPTIMIZED_DATA filegroup.|  
|Feature|ANSI_PADDING OFF|The session option **ANSI_PADDING** must be ON when creating memory-optimized tables or natively compiled stored procedures. Execute **SET ANSI_PADDING ON** before running the CREATE statement.|  
|Option|DATA_COMPRESSION|Data compression is not supported for memory-optimized tables. Remove the option from the table definition.|  
|Feature|DTC|Memory-optimized tables and natively compiled stored procedures cannot be accessed from distributed transactions. Use SQL transactions instead.|  
|Operation|Memory-optimized tables as target of MERGE|Memory-optimized tables cannot be the target of a **MERGE** operation. Use **INSERT**, **UPDATE**, and **DELETE** statements instead.|
