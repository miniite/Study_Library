---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/durability_for_memory_optimized_tables/04_Access_data_and_delta_files"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/durability-for-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Durability for memory-optimized tables - Access data and delta files

[← Populate data and delta files](<03_Populate_data_and_delta_files.md>) · [Merge data and delta files →](<05_Merge_data_and_delta_files.md>) · section 4/5 of [Durability for memory-optimized tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how In-Memory OLTP provides full durability for memory-optimized tables, by using transaction logging and by saving data changes to on-disk storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/durability-for-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/durability-for-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data and delta file pairs are accessed when the following events occur.

### Offline checkpoint workers

This thread appends inserts and deletes to memory-optimized data rows, to the corresponding data and delta file pairs. SQL Server 2014 (12.x) has one offline checkpoint worker. SQL Server 2016 (13.x) and later versions have multiple checkpoint workers.

### Merge operation

The operation merges one or more data and delta file pairs and creates a new data and delta file pair.

### During crash recovery

When SQL Server is restarted or the database is brought back online, the memory-optimized data is populated using the data and delta file pairs. The delta file acts as a filter for the deleted rows when reading the rows from the corresponding data file. Because each data and delta file pair is independent, these files are loaded in parallel to reduce the time taken to populate data into memory. Once the data is loaded into memory, the In-Memory OLTP engine applies the active transaction log records not yet covered by the checkpoint files so that the memory-optimized data is complete.

### During restore operation

The In-Memory OLTP checkpoint files are created from the database backup, and then one or more transaction log backups are applied. As with crash recovery, the In-Memory OLTP engine loads data into memory in parallel, to minimize the effect on recovery time.
