---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/memory_management_architecture_guide/01_Windows_Virtual_Memory_Manager_SQL"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Memory management architecture guide - Windows Virtual Memory Manager + SQL Server memory architecture

[← overview](<_index.md>) · [Changes to memory management starting with SQL Server 2012 →](<02_Changes_to_memory_management_start.md>) · section 1/10 of [Memory management architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Learn about memory management architecture in SQL Server, including changes to memory management in previous versions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Windows Virtual Memory Manager

The committed regions of address space are mapped to the available physical memory by the Windows Virtual Memory Manager (VMM).

For more information on the amount of physical memory supported by different operating systems, see the Windows documentation on [Memory Limits for Windows Releases](https://learn.microsoft.com/en-us/windows/desktop/Memory/memory-limits-for-windows-releases).

Virtual memory systems allow the over-commitment of physical memory, so that the ratio of virtual-to-physical memory can exceed 1:1. As a result, larger programs can run on computers with various physical memory configurations. However, using significantly more virtual memory than the combined average working sets of all the processes can cause poor performance.

SQL Server dynamically acquires and frees memory as required. Typically, an administrator doesn't have to specify how much memory should be allocated to SQL Server, although the option still exists and is required in some environments.

One of the primary design goals of all database software is to minimize disk I/O because disk reads and writes are among the most resource-intensive operations. SQL Server builds a buffer pool in memory to hold pages read from the database. Much of the code in SQL Server is dedicated to minimizing the number of physical reads and writes between the disk and the buffer pool. SQL Server tries to reach a balance between two goals:

- Keep the buffer pool from becoming so large that the entire system is low on memory.
- Minimize physical I/O to the database files by maximizing the size of the buffer pool.

In a heavily loaded system, some large queries that require a large amount of memory to run can't get the minimum amount of requested memory, and receive a time-out error while waiting for memory resources. To resolve this, increase the [query wait Option](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-query-wait-server-configuration-option). For a parallel query, consider reducing the [max degree of parallelism](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-degree-of-parallelism-server-configuration-option) value.

In a heavily loaded system under memory pressure, queries with merge join, sort, and bitmap in the query plan can drop the bitmap when the queries don't get the minimum required memory for the bitmap. This can affect the query performance and if the sorting process can't fit in memory, it can increase the usage of worktables in `tempdb` database, causing `tempdb` to grow. To resolve this problem, add physical memory, or tune the queries to use a different and faster query plan.

### Conventional (virtual) memory

All SQL Server editions support conventional memory on 64-bit platform. The SQL Server process can access virtual address space up to operating system maximum on x64 architecture.

> **Note**
> Starting with SQL Server 2025 (17.x), SQL Server Standard edition supports up to 256 GB. In SQL Server 2022 (16.x) and earlier versions, SQL Server Standard edition supports up to 128 GB.

With IA64 architecture, the limit was 7 TB (IA64 not supported in SQL Server 2012 (11.x) and later versions).

For more information, see [Memory Limits for Windows](https://learn.microsoft.com/en-us/windows/win32/memory/memory-limits-for-windows-releases).

### Address Windows Extensions (AWE) memory

By using [Address Windowing Extensions](https://learn.microsoft.com/en-us/windows/win32/memory/address-windowing-extensions) (AWE) and the *Lock pages in memory* (LPIM) privilege required by AWE, you can keep most of SQL Server process memory *locked* in physical RAM under low virtual memory conditions. This happens in both 32-bit and 64-bit AWE allocations. The locking of memory occurs because AWE memory doesn't go through the Virtual Memory Manager in Windows, which controls paging of memory. The AWE memory allocation API requires the *Lock pages in memory* (SeLockMemoryPrivilege) privilege; see [AllocateUserPhysicalPages notes](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-allocateuserphysicalpages#remarks). Therefore, the main benefit of using the AWE API is to keep most of the memory resident in RAM if there's memory pressure on the system. For information on how to allow SQL Server to use AWE, see [Enable the Lock pages in memory option (Windows)](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/enable-the-lock-pages-in-memory-option-windows).

If LPIM is granted, we strongly recommend that you set `max server memory (MB)` to a specific value, rather than leaving the default of 2,147,483,647 megabytes (MB). For more information, see [Server memory configuration options: Set options manually](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/server-memory-server-configuration-options#manually) and [Lock pages in memory (LPIM)](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/server-memory-server-configuration-options#lock-pages-in-memory-lpim).

If LPIM isn't enabled, SQL Server switches to using conventional memory and in cases of OS memory exhaustion, and the [MSSQLSERVER_17890](https://learn.microsoft.com/en-us/sql/relational-databases/errors-events/mssqlserver-17890-database-engine-error) error might be reported in the error log. The error resembles the following example:

```output
A significant part of SQL Server process memory has been paged out. This may result in a performance degradation. Duration: #### seconds. Working set (KB): ####, committed (KB): ####, memory utilization: ##%.
```

<a id="changes-to-memory-management-starting-2012-11x-gm"></a>
