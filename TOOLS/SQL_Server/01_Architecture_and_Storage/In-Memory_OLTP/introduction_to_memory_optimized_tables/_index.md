---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/introduction_to_memory_optimized_tables"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/introduction-to-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Introduction to Memory-Optimized Tables

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/introduction-to-memory-optimized-tables)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about memory-optimized tables, which are durable and support transactions that are atomic, consistent, isolated, and durable.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/introduction-to-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/introduction-to-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  Memory-optimized tables are created using [CREATE TABLE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-transact-sql).  
  
 Memory-optimized tables are fully durable by default, and, like transactions on (traditional) disk-based tables, transactions on memory-optimized tables are fully atomic, consistent, isolated, and durable (ACID). Memory-optimized tables and natively compiled stored procedures support only a subset of Transact-SQL features.
 
Starting with SQL Server 2016, and in Azure SQL Database, there are no limitations for [collations or code pages](https://learn.microsoft.com/en-us/sql/relational-databases/collations/collation-and-unicode-support) that are specific to In-Memory OLTP.
  
 The primary storage for memory-optimized tables is the main memory. Rows in the table are read from and written to memory. A second copy of the table data is maintained on disk, but only for durability purposes. See [Creating and Managing Storage for Memory-Optimized Objects](<../creating_and_managing_storage_for_memory_opti.md>) for more information about durable tables. Data in memory-optimized tables is only read from disk during database recovery (for example, after a server restart).  
  
 For even greater performance gains, In-Memory OLTP supports durable tables with transaction durability delayed. Delayed durable transactions are saved to disk soon after the transaction commits and control is returned to the client. In exchange for the increased performance, committed transactions that aren't persisted to disk are lost in a server crash or fail over.  
  
 Besides the default durable memory-optimized tables, SQL Server also supports non-durable memory-optimized tables, which aren't logged and their data isn't persisted on disk. This means that transactions on these tables don't require any disk IO, but the data is lost if there is a server crash or failover.  
  
 In-Memory OLTP is integrated with SQL Server to provide a seamless experience in all areas such as development, deployment, manageability, and supportability. A database can contain in-memory as well as disk-based objects.  
  
 Rows in memory-optimized tables are versioned. This means that each row in the table potentially has multiple versions. All row versions are maintained in the same table data structure. Row versioning is used to allow concurrent reads and writes on the same row. For more information about concurrent reads and writes on the same row, see [Transactions with Memory-Optimized Tables](<../transactions_with_memory_optimized_tables/_index.md>).  
  
 The following figure illustrates multi-versioning. The figure shows a table with three rows and each row has different versions.  
  
![Multi-versioning.](<../../../_media/hekaton_tables_1_d8edab.gif>)  
  
 The table has three rows: r1, r2, and r3. r1 has three versions, r2 has two versions, and r3 has four versions. Different versions of the same row don't necessarily occupy consecutive memory locations. The different row versions can be dispersed throughout the table data structure.  
  
 The memory-optimized table data structure can be seen as a collection of row versions. Rows in disk-based tables are organized in pages and extents, and individual rows addressed using page number and page offset, row versions in memory-optimized tables are addressed using 8-byte memory pointers.  
  
 Data in memory-optimized tables is accessed in two ways:  
  
-   Through natively compiled stored procedures.  
  
-   Through interpreted Transact-SQL, outside of a natively compiled stored procedure. These Transact-SQL statements may be either inside interpreted stored procedures or they may be ad hoc Transact-SQL statements.

## Sections (read in order)

1. [Accessing Data in Memory-Optimized Tables](<01_Accessing_Data_in_Memory_Optimized.md>)
2. [Performance and Scalability](<02_Performance_and_Scalability.md>)
3. [Row-Level Security in Memory-Optimized Tables](<03_Row_Level_Security_in_Memory_Optim.md>)
