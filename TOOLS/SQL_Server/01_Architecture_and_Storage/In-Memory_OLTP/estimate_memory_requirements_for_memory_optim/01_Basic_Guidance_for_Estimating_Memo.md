---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/estimate_memory_requirements_for_memory_optim/01_Basic_Guidance_for_Estimating_Memo"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/estimate-memory-requirements-for-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Estimate Memory Requirements for Memory-Optimized Tables - Basic Guidance for Estimating Memory Requirements

[← overview](<_index.md>) · [Detailed Computation of Memory Requirements →](<02_Detailed_Computation_of_Memory_Req.md>) · section 1/3 of [Estimate Memory Requirements for Memory-Optimized Tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn about memory use and management scenarios for memory-optimized tables in SQL Server, which require sufficient memory for all the rows and indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/estimate-memory-requirements-for-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/estimate-memory-requirements-for-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In SQL Server 2016 (13.x) and later versions, there's no limit on the size of memory-optimized tables, though the tables do need to fit in memory. In SQL Server 2014 (12.x), the supported data size is 256 GB for SCHEMA_AND_DATA tables.

The size of a memory-optimized table corresponds to the size of data plus some overhead for row headers. The size of the memory-optimized table roughly corresponds to the size of the clustered index or heap of the original disk-based table.

Indexes on memory-optimized tables tend to be smaller than nonclustered indexes on disk-based tables. The size of nonclustered indexes is in the order of `[primary key size] * [row count]`. The size of hash indexes is `[bucket count] * 8 bytes`. 

When there's an active workload, extra memory is needed to account for row versioning and various operations. The required amount of memory depends on the workload, but to be safe the recommendation is to start with two times the expected size of memory-optimized tables and indexes, and observe the actual memory consumption. The overhead for row versioning always depends on the characteristics of the workload - especially long-running transactions increase the overhead. For most workloads using larger databases (for example, greater than 100 GB), overhead tends to be limited (25 percent or less).

For more information about potential memory overhead in the In-Memory OLTP engine, see [Memory fragmentation](#memory-fragmentation).
