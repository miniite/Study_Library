---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/table_and_row_size_in_memory_optimized_tables"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/table-and-row-size-in-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Table and row size in memory-optimized tables

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/table-and-row-size-in-memory-optimized-tables)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about table and row size for memory-optimized tables. You can create a table with multiple large and LOB columns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/table-and-row-size-in-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/table-and-row-size-in-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Before SQL Server 2016 (13.x), the in-row data size of a memory-optimized table couldn't be longer than [8,060 bytes](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp). However, starting with SQL Server 2016 (13.x), and in Azure SQL Database, you can create a memory-optimized table with multiple large columns (for example, multiple **varbinary(8000)** columns) and LOB columns (that is, **varbinary(max)**, **varchar(max)**, and **nvarchar(max)**) and perform operations on them using natively compiled Transact-SQL (T-SQL) modules and table types.

Columns that don't fit in the 8,060-byte row size limit are placed off-row, in a separate internal table. Each off-row column has a corresponding internal table, which in turn has a single nonclustered index. For details about these internal tables used for off-row columns, see [sys.memory_optimized_tables_internal_attributes](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-memory-optimized-tables-internal-attributes-transact-sql).

There are certain scenarios where it's useful to compute the size of the row and the table:

- How much memory a table uses.

  - The amount of memory used by the table can't be calculated exactly. Many factors affect the amount of memory used. Factors such as page-based memory allocation, locality, caching, and padding. Also, multiple versions of rows that either have active transactions associated or that are waiting for garbage collection.

  - The minimum size required for the data and indexes in the table is given by the calculation for `<table size>`, discussed later in this article.

  - Calculating memory use is at best an approximation and you're advised to include capacity planning in your deployment plans.

- The data size of a row, and does it fit in the 8,060-byte row size limitation? To answer these questions, use the computation for `<row body size>`, discussed later in this article.

A memory-optimized table consists of a collection of rows and indexes that contain pointers to rows. The following figure illustrates a table with indexes and rows, which in turn have row headers and bodies:

![Diagram of memory optimized table.](<../../../_media/memory_optimized_table_2c5a39.png>)

## Sections (read in order)

1. [Compute table size](<01_Compute_table_size.md>)
2. [Compute row body size](<02_Compute_row_body_size.md>)
3. [Example: Table and row size computation](<03_Example_Table_and_row_size_computa.md>)
