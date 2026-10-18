---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/plan_your_adoption_of_in_memory_oltp_features/04_D_Performance"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Plan your adoption of In-Memory OLTP Features in SQL Server - D. Performance

[← C. Administrative maintenance](<03_C_Administrative_maintenance.md>) · [E. Limitations of native procs →](<05_E_Limitations_of_native_procs.md>) · section 4/6 of [Plan your adoption of In-Memory OLTP Features in SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how the adoption of In-Memory OLTP features in SQL Server affects other aspects of your business system.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes situations where the excellent performance of memory-optimized tables can be held below full potential.

### D.1 Index considerations

All indexes on a memory-optimized table are created and managed by the table-related statements CREATE TABLE and ALTER TABLE. You cannot target a memory-optimized table with a CREATE INDEX statement.

The traditional B-tree nonclustered index is often the sensible and simple choice when you first implement a memory-optimized table. Later, after you see how your application performs, you can consider swapping another index type.

> **Note**
> Documentation uses the term B-tree generally in reference to indexes. In rowstore indexes, the Database Engine implements a B+ tree. This does not apply to columnstore indexes or indexes on memory-optimized tables. For more information, see the [SQL Server and Azure SQL index architecture and design guide](<../../../02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/_index.md>).

Two special types of indexes need discussion in the context of a memory-optimized table: Hash indexes, and Columnstore indexes.

For an overview of indexes on memory-optimized tables, see:

- [Indexes for Memory-Optimized Tables](<../../../02_Indexing/Memory_Optimized_Indexes/indexes_for_memory_optimized_tables/_index.md>)

#### Hash indexes

Hash indexes can be the fastest format for accessing one specific row by its exact primary key value by using the '**=**' operator.

- Inexact operators such as '**!=**', '**>**', or '**BETWEEN**' would harm performance if used with a hash index.

- A hash index might not be the best choice if the rate of key value duplication becomes too high.

- Guard against underestimating how many *buckets* your hash index might need, to avoid long chains within individual buckets. For details, see:
    - [Hash Indexes for Memory-Optimized Tables](<../../../02_Indexing/Memory_Optimized_Indexes/hash_indexes_for_memory_optimized_tables/_index.md>)

#### Nonclustered columnstore indexes

Memory-optimized tables deliver high throughput of typical business transactional data, in the paradigm we call *online transaction processing* or *OLTP*. Columnstore indexes deliver high throughput of aggregations and similar processing we call *Analytics*. In years past the best approach available for satisfying the needs of both OLTP and Analytics was to have separate tables with heavy movement of data, and with some degree of data duplication. Today a simpler **hybrid solution** is available: have a columnstore index on a memory-optimized table.

- A [columnstore index](<../../../02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_overview/_index.md>) can be built on a disk-based table, even as the clustered index. But on a memory-optimized table a columnstore index cannot be clustered.

- LOB or off-row columns for a memory-optimized table prevent the creation of a columnstore index on the table.

- No ALTER TABLE statement can be executed against a memory-optimized table while a columnstore index exists on the table.
    - As of August 2016, Microsoft has near-term plans to improve the performance of re-creating the columnstore index.

### D.2 LOB and off-row columns

Large objects (LOBs) are columns of such types as varchar(**max**). Having a couple of LOB columns on a memory-optimized table probably does not harm performance enough to matter. But do avoid having more LOB columns than your data needs. The same advice applies to off-row columns. Do not define a column as nvarchar(3072) if varchar(512) will suffice.

A bit more about LOB and off-row columns is available at:

- [Table and Row Size in Memory-Optimized Tables](<../table_and_row_size_in_memory_optimized_tables/_index.md>)
- [Supported Data Types for In-Memory OLTP](<../supported_data_types_for_in_memory_oltp.md>)
