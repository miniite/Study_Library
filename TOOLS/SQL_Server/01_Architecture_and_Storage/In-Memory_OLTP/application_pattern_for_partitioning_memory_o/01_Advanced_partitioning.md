---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/application_pattern_for_partitioning_memory_o/01_Advanced_partitioning"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/application-pattern-for-partitioning-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Application pattern for partitioning memory-optimized tables - Advanced partitioning

[← overview](<_index.md>) · [Code sample →](<02_Code_sample.md>) · section 1/2 of [Application pattern for partitioning memory-optimized tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn about the In-Memory OLTP application design pattern that stores current, active data in a memory-optimized table and older data in a partitioned table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/application-pattern-for-partitioning-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/application-pattern-for-partitioning-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The design intends to mimic having a partitioned table that also has one memory-optimized partition. For this design to work, make sure that the tables share a common schema. The code sample later in this article shows the technique.

New data is always considered hot. Hot data is inserted and updated in the memory-optimized table. Cold data is maintained in the traditional partitioned table. Periodically, a stored procedure adds a new partition. The partition contains the latest cold data that was moved out of the memory-optimized table.

If an operation needs only hot data, it can use natively compiled stored procedures to access the data. Operations that might access hot or cold data must use interpreted Transact-SQL, to join the memory-optimized table with the partitioned table.

### Add a partition

Data that recently became cold must be moved into the partitioned table. The steps for this periodic partition swap are as follows:

1. For the data in the memory-optimized table, determine the datetime that is the boundary or cutoff between hot versus newly cold data.

1. Insert the newly cold data, from the In-Memory OLTP table, into a `cold_staging` table.

1. Delete the same cold data from the memory-optimized table.

1. Swap the `cold_staging` table into a partition.

1. Add the partition.

#### Maintenance window

One of the preceding steps is to delete the newly cold data from the memory-optimized table. There's a time interval between this deletion and the final step that adds the new partition. During this interval, any application that attempts to read the newly cold data fails.

For a related sample, see [Application-Level Partitioning](<../application_level_partitioning.md>).
