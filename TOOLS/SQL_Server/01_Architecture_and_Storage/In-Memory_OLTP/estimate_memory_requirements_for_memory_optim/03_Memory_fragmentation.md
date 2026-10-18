---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/estimate_memory_requirements_for_memory_optim/03_Memory_fragmentation"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/estimate-memory-requirements-for-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Estimate Memory Requirements for Memory-Optimized Tables - Memory fragmentation

[← Detailed Computation of Memory Requirements](<02_Detailed_Computation_of_Memory_Req.md>) · [overview ↑](<_index.md>) · section 3/3 of [Estimate Memory Requirements for Memory-Optimized Tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn about memory use and management scenarios for memory-optimized tables in SQL Server, which require sufficient memory for all the rows and indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/estimate-memory-requirements-for-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/estimate-memory-requirements-for-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To avoid the overhead of memory allocation calls and to improve performance, the In-Memory OLTP engine always requests memory from the SQL Server Operating System (SQLOS) using 64-KB blocks, referred to as superblocks.

Each superblock contains memory allocations only within a specific size range, referred to as sizeclass. For example, superblock **A** might have memory allocations in the 1-16 byte sizeclass, while superblock **B** might have memory allocations in the 17-32 byte sizeclass, and so on.

By default, superblocks are also partitioned by logical CPU. That means that for each logical CPU, there is a separate set of superblocks, further broken down by sizeclass. This reduces memory allocation contention among requests executing on different CPUs.

When the In-Memory OLTP engine makes a new memory allocation, it first attempts to find free memory in an existing superblock for the requested sizeclass and for the CPU processing the request. If this attempt is successful, the value in the `used_bytes` column in [sys.dm_xtp_system_memory_consumers](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xtp-system-memory-consumers-transact-sql) for a specific memory consumer increases by the requested memory size, but the value in the `allocated_bytes` column remains the same.

If there is no free memory in existing superblocks, a new superblock is allocated and value in the `used_bytes` increases by the requested memory size, while the value in the `allocated_bytes` column increases by 64 KB.

Over time, as memory in superblocks is allocated and deallocated, the total amount of memory consumed by the In-Memory OLTP engine might become significantly larger than the amount of used memory. In other words, memory can become fragmented.

[Garbage collection](<../in_memory_oltp_garbage_collection.md>) might reduce the used memory, but it only reduces the allocated memory if one or more superblocks become empty and are deallocated. This applies to both automatic and forced garbage collection using the [sys.sp_xtp_force_gc](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-xtp-force-gc-transact-sql) system stored procedure.

If the In-Memory OLTP engine memory fragmentation and allocated memory usage become higher than expected, you can enable [trace flag 9898](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql#tf9898). This changes superblock partitioning scheme from per-CPU to per-NUMA node, reducing the total number of superblocks and the potential for high memory fragmentation.

This optimization is more relevant for large machines with many logical CPUs. The tradeoff of this optimization is a potential increase in memory allocation contention resulting from fewer superblocks, which might reduce the overall workload throughput. Depending on workload patterns, throughput reduction from using per-NUMA memory partitioning may or may not be noticeable.

## Related content

- [Plan your adoption of In-Memory OLTP Features in SQL Server](<../plan_your_adoption_of_in_memory_oltp_features/_index.md>)
