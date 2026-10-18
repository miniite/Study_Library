---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/creating_and_managing_storage_for_memory_opti"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/creating-and-managing-storage-for-memory-optimized-objects"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage storage for memory-optimized objects

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/creating-and-managing-storage-for-memory-optimized-objects)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about attributes of memory-optimized tables and disk-based tables. Use these resources to create and manage storage for memory-optimized objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/creating-and-managing-storage-for-memory-optimized-objects](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/creating-and-managing-storage-for-memory-optimized-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The In-Memory OLTP engine is integrated into SQL Server, which lets you have both memory-optimized tables and (traditional) disk-based tables in the same database. However, the storage structure for memory-optimized tables is different from disk-based tables.

Storage for disk-based table has following key attributes:

- Mapped to a filegroup and the filegroup contains one or more files.

- Each file is divided into extents of eight pages, and each page is 8 kilobytes (8,192 bytes) in size.

- An extent can be shared across multiple tables, but there's a one-to-one mapping between an allocated page and the table or index. In other words, a page can't have rows from two or more tables or index.

- The data is moved into memory (the buffer pool) as needed and the modified or newly created pages are asynchronously written to the disk generating mostly random IO.

Storage for memory-optimized tables has following key attributes:

- All memory-optimized tables are mapped to a memory-optimized data-filegroup. This filegroup uses syntax and semantics similar to Filestream.

- There are no pages and the data is persisted as a row.

- All changes to memory-optimized tables are stored by appending to active files. Both reading and writing to files is sequential.

- An update is implemented as a delete followed by an insert. The deleted rows aren't immediately removed from the storage. The deleted rows are removed by a background process, called `MERGE`, based on a policy as described in [Durability for Memory-Optimized Tables](<durability_for_memory_optimized_tables/_index.md>).

- Unlike disk-based tables, storage for memory-optimized tables isn't compressed. When migrating a compressed (`ROW` or `PAGE`) disk-based table to memory-optimized table, you need to account for the change in size.

- A memory-optimized table can be durable or can be non-durable. You only need to configure storage for durable memory-optimized tables.

This section describes checkpoint file pairs and other aspects of how data in memory-optimized tables is stored.

Articles in this section:

- [Configuring Storage for Memory-Optimized Tables](<configuring_storage_for_memory_optimized_tabl.md>)
- [The memory-optimized filegroup](<the_memory_optimized_filegroup.md>)
- [Durability for Memory-Optimized Tables](<durability_for_memory_optimized_tables/_index.md>)
- [Checkpoint Operation for Memory-Optimized Tables](<checkpoint_operation_for_memory_optimized_tab.md>)
- [Defining Durability for Memory-Optimized Objects](<defining_durability_for_memory_optimized_obje.md>)
- [Comparing Disk-Based Table Storage to Memory-Optimized Table Storage](<comparing_disk_based_table_storage_to_memory.md>)

## Related content

- [In-Memory OLTP overview and usage scenarios](<overview_and_usage_scenarios/_index.md>)
