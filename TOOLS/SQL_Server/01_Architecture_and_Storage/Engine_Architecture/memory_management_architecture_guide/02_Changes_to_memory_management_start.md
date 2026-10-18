---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/memory_management_architecture_guide/02_Changes_to_memory_management_start"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Memory management architecture guide - Changes to memory management starting with SQL Server 2012

[← Windows Virtual Memory Manager + SQL Server memory architecture](<01_Windows_Virtual_Memory_Manager_SQL.md>) · [Changes to memory_to_reserve starting with SQL Server 2012 →](<03_Changes_to_memory_to_reserve_start.md>) · section 2/10 of [Memory management architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Learn about memory management architecture in SQL Server, including changes to memory management in previous versions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In older versions of SQL Server, memory allocation was done using five different mechanisms:

- **Single-Page Allocator (SPA)**, including only memory allocations that were less than, or equal to 8 KB in the SQL Server process. The `max server memory (MB)` and `min server memory (MB)` configuration options determined the limits of physical memory that the SPA consumed. The Buffer Pool was simultaneously the mechanism for SPA, and the largest consumer of single-page allocations.

- **Multi-Page Allocator (MPA)**, for memory allocations that request more than 8 KB.

- **CLR Allocator**, including the SQL CLR heaps and its global allocations that are created during CLR initialization.

- Memory allocations for **[thread stacks](<_index.md>)** in the SQL Server process.

- **Direct Windows allocations (DWA)**, for memory allocation requests made directly to Windows. These include Windows heap usage and direct virtual allocations made by modules that are loaded into the SQL Server process. Examples of such memory allocation requests include allocations from extended stored procedure DLLs, objects that are created by using Automation procedures (`sp_OA` calls), and allocations from linked server providers.

Starting with SQL Server 2012 (11.x), Single-Page allocations, Multi-Page allocations and CLR allocations are all consolidated into an **"Any size" Page Allocator**, and included in memory limits controlled by `max server memory (MB)` and `min server memory (MB)` configuration options. This change provided a more accurate sizing ability for all memory requirements that go through the SQL Server memory manager.

> **Important**
> Carefully review your current `max server memory (MB)` and `min server memory (MB)` configurations after you upgrade to SQL Server 2012 (11.x) and later versions. This is because starting in SQL Server 2012 (11.x), such configurations now include and account for more memory allocations compared to earlier versions.
> These changes apply to both 32-bit and 64-bit versions of SQL Server 2012 (11.x) and SQL Server 2014 (12.x), and 64-bit versions of SQL Server 2016 (13.x) and later versions.

The following table indicates whether a specific type of memory allocation is controlled by the `max server memory (MB)` and `min server memory (MB)` configuration options:

| Type of memory allocation | SQL Server 2005 (9.x), SQL Server 2008 (10.0.x) and SQL Server 2008 R2 (10.50.x) | Starting with SQL Server 2012 (11.x) |
| --- | --- | --- |
| Single-page allocations | Yes | Yes, consolidated into "any size" page allocations |
| Multi-page allocations | No | Yes, consolidated into "any size" page allocations |
| CLR allocations | No | Yes |
| Thread stacks memory | No | No |
| Direct allocations from Windows | No | No |

### SQL Server might commit memory over the max server memory setting

Starting with SQL Server 2012 (11.x), SQL Server might allocate more memory than the value specified in the `max server memory (MB)` setting. This behavior can occur when the **Total Server Memory (KB)** value has already reached the **Target Server Memory (KB)** setting, as specified by `max server memory (MB)`. If there's insufficient contiguous free memory to meet the demand of multi-page memory requests (more than 8 KB) because of memory fragmentation, SQL Server can perform over-commitment instead of rejecting the memory request.

As soon as this allocation is performed, the Resource Monitor background task starts to signal all memory consumers to release the allocated memory, and tries to bring the **Total Server Memory (KB)** value below the **Target Server Memory (KB)** specification. Therefore, SQL Server memory usage could briefly exceed the `max server memory (MB)` setting. In this situation, the **Total Server Memory (KB)** performance counter reading exceeds the `max server memory (MB)` and **Target Server Memory (KB)** settings.

This behavior is typically observed during the following operations:

- Large columnstore index queries
- Large [batch mode on rowstore](<../../../04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing_details/06_Batch_mode_on_rowstore.md#batch-mode-on-rowstore>) queries
- Columnstore index (re)builds, which use large volumes of memory to perform Hash and Sort operations
- Backup operations that require large memory buffers
- Tracing operations that have to store large input parameters
- Large memory grant requests

If you observe this behavior frequently, consider using [trace flag 8121](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql#tf8121) in SQL Server 2019 (15.x) to allow the Resource Monitor to clean up more quickly. Starting with SQL Server 2022 (16.x), this functionality is enabled by default, and the trace flag has no effect.

<a id="changes-to-memory-management-starting-with-"></a>
