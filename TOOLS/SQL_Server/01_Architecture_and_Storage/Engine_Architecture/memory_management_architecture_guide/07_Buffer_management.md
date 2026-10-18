---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/memory_management_architecture_guide/07_Buffer_management"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Memory management architecture guide - Buffer management

[← Effects of min memory per query](<06_Effects_of_min_memory_per_query.md>) · [Understand non-uniform memory access →](<08_Understand_non_uniform_memory_acce.md>) · section 7/10 of [Memory management architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Learn about memory management architecture in SQL Server, including changes to memory management in previous versions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The primary purpose of a SQL Server database is to store and retrieve data, so intensive disk I/O is a core characteristic of the Database Engine. And because disk I/O operations can consume many resources and take a relatively long time to finish, SQL Server focuses on making I/O highly efficient. Buffer management is a key component in achieving this efficiency. The buffer management component consists of two mechanisms: the *buffer manager* to access and update database pages, and the *buffer cache* (also called the *buffer pool*), to reduce database file I/O.

For a detailed explanation of disk I/O in SQL Server, see [SQL Server I/O fundamentals](<../sql_server_storage_guide/_index.md>).

### How buffer management works

A buffer is an 8-KB page in memory, the same size as a data or index page. Thus, the buffer cache is divided into 8-KB pages. The buffer manager manages the functions for reading data or index pages from the database disk files into the buffer cache, and writing modified pages back to disk. A page remains in the buffer cache until the buffer manager needs the buffer area to read in more data. Data is written back to disk only if it's modified. Data in the buffer cache can be modified multiple times before being written back to disk. For more information, see [Read data pages in the Database Engine](<../../Pages_and_Extents/reading_pages.md>) and [Write pages in the Database Engine](<../../Pages_and_Extents/writing_pages.md>).

When SQL Server starts, it computes the size of virtual address space for the buffer cache based on several parameters such as the amount of physical memory on the system, the configured number of maximum server threads, and various startup parameters. SQL Server reserves this computed amount of its process virtual address space (called the memory target) for the buffer cache, but it acquires (commits) only the required amount of physical memory for the current load. You can query the `committed_target_kb` and `committed_kb` columns in the [sys.dm_os_sys_info](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-os-sys-info-transact-sql) catalog view to return the number of pages reserved as the memory target and the number of pages currently committed in the buffer cache, respectively.

The interval between SQL Server startup and when the buffer cache obtains its memory target is called ramp-up. During this time, read requests fill the buffers as needed. For example, a single 8-KB page read request fills a single buffer page. This means the ramp-up depends on the number and type of client requests. Ramp-up is expedited by transforming single page read requests into aligned eight page requests (making up one extent). This allows the ramp-up to finish much faster, especially on machines with a lot of memory. For more information about pages and extents, see [Page and extent architecture guide](<../../Pages_and_Extents/pages_and_extents_architecture_guide/_index.md>).

Because the buffer manager uses most of the memory in the SQL Server process, it cooperates with the memory manager to allow other components to use its buffers. The buffer manager interacts primarily with the following components:

- Resource Manager to control overall memory usage and, in 32-bit platforms, to control address space usage.
- Database Manager and the SQL Server Operating System (SQLOS) for low-level file I/O operations.
- Log Manager for write-ahead logging.

### Supported features

The buffer manager supports the following features:

- The buffer manager is *non-uniform memory access (NUMA)* aware. Buffer cache pages are distributed across hardware NUMA nodes, which allows a thread to access a buffer page that is allocated on the local NUMA node rather than from foreign memory.
- The buffer manager supports *Hot Add Memory*, which allows users to add physical memory without restarting the server.
- The buffer manager supports *large pages* on 64-bit platforms. The page size is specific to the version of Windows.

  > **Note**
  > Prior to SQL Server 2012 (11.x), enabling large pages in SQL Server requires [trace flag 834](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql).

- The buffer manager provides extra diagnostics that are exposed through dynamic management views. You can use these views to monitor various operating system resources that are specific to SQL Server. For example, you can use the [sys.dm_os_buffer_descriptors](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-os-buffer-descriptors-transact-sql) view to monitor the pages in the buffer cache.

### Memory pressure detection

Memory pressure is a condition resulting from memory shortage, and can result in:

- Extra I/Os (such as very active lazy writer background thread)
- Higher recompile ratio
- Longer running queries (if memory grant waits exist)
- Extra CPU cycles

This situation can be triggered by external or internal causes. External causes include:

- Available physical memory (RAM) is low. This causes the system to trim working sets of currently running processes, which can result in overall slowdown. SQL Server can reduce the commit target of the buffer pool and start trimming internal caches more often.
- Overall available system memory (which includes the system page file) is low. This can cause the system to fail memory allocations, as it's unable to page out currently allocated memory.

Internal causes include:

- Responding to the external memory pressure, when the SQL Server Database Engine sets lower memory usage caps.
- Memory settings were manually lowered by reducing the *max server memory* configuration.
- Changes in memory distribution of internal components between the several caches.

The SQL Server Database Engine implements a framework dedicated to detecting and handling memory pressure, as part of its dynamic memory management. This framework includes the background task called Resource Monitor. The Resource Monitor task monitors the state of external and internal memory indicators. Once one of these indicators changes status, it calculates the corresponding notification and it broadcasts it. These notifications are internal messages from each of the engine components, and stored in ring buffers.

Two ring buffers hold information relevant to dynamic memory management:

- The Resource Monitor ring buffer, which tracks Resource Monitor activity like was memory pressure signaled or not. This ring buffer has status information depending on the current condition of `RESOURCE_MEMPHYSICAL_HIGH`, `RESOURCE_MEMPHYSICAL_LOW`, `RESOURCE_MEMPHYSICAL_STEADY`, or `RESOURCE_MEMVIRTUAL_LOW`.

- The Memory Broker ring buffer, which contains records of memory notifications for each Resource Governor resource pool. As internal memory pressure is detected, low memory notification is turned on for components that allocate memory, to trigger actions meant to balance the memory between caches.

Memory brokers monitor the demand consumption of memory by each component and then based on the information collected, it calculates and optimal value of memory for each of these components. There's a set of brokers for each Resource Governor resource pool. This information is then broadcast to each of the components, which grow or shrink their usage as required.

For more information about memory brokers, see [sys.dm_os_memory_brokers](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-os-memory-brokers-transact-sql).

### Error detection

Database pages can use one of two optional mechanisms that help ensure the integrity of the page, from the time it's written to disk, until it's read again: *torn page protection* and *checksum protection*. These mechanisms allow an independent method of verifying the correctness of not only the data storage, but hardware components such as controllers, drivers, cables, and even the operating system. The protection is added to the page just before writing it to disk, and verified after it's read from disk.

SQL Server retries any read that fails with a checksum, torn page, or other I/O error four times. If the read is successful in any one of the retry attempts, a message is written to the error log and the command that triggered the read continues. If the retry attempts fail, the command fails with the [MSSQLSERVER_824](https://learn.microsoft.com/en-us/sql/relational-databases/errors-events/mssqlserver-824-database-engine-error) error.

The kind of page protection used is an attribute of the database containing the page. Checksum protection is the default protection for databases created in SQL Server 2005 (9.x) and later versions. The page protection mechanism is specified at database creation time, and can be altered by using `ALTER DATABASE SET`. You can determine the current page protection setting by querying the `page_verify_option` column in the [sys.databases](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-databases-transact-sql) catalog view or the `IsTornPageDetectionEnabled` property of the [DATABASEPROPERTYEX](https://learn.microsoft.com/en-us/sql/t-sql/functions/databasepropertyex-transact-sql) function.

> **Note**
> If the page protection setting is changed, the new setting doesn't immediately affect the entire database. Instead, pages adopt the current protection level of the database whenever they are written next. This means that the database might be composed of pages with different kinds of protection.

#### Torn page protection

Torn page protection, introduced in SQL Server 2000 (8.x), is primarily a way of detecting page corruptions due to power failures. For example, an unexpected power failure might leave only part of a page written to disk. When torn page protection is used, a specific 2-bit signature pattern for each 512-byte sector in the 8-kilobyte (KB) database page and stored in the database page header when the page is written to disk.

When the page is read from disk, the torn bits stored in the page header are compared to the actual page sector information. The signature pattern alternates between binary `01` and `10` with every write, so it's always possible to tell when only a portion of the sectors made it to disk: if a bit is in the wrong state when the page is later read, the page was written incorrectly and a torn page is detected. Torn page detection uses minimal resources; however, it doesn't detect all errors caused by disk hardware failures. For information on setting torn page detection, see [ALTER DATABASE SET Options](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#page_verify).

#### Checksum protection

Checksum protection, introduced in SQL Server 2005 (9.x), provides stronger data integrity checking. A checksum is calculated for the data in each page that is written, and stored in the page header. Whenever a page with a stored checksum is read from disk, the database engine recalculates the checksum for the data in the page and raises error 824 if the new checksum is different from the stored checksum. Checksum protection can catch more errors than torn page protection because it's affected by every byte of the page, however, it's moderately resource-intensive.

When checksum is enabled, errors caused by power failures and flawed hardware or firmware can be detected any time the buffer manager reads a page from disk. For information on setting checksum, see [ALTER DATABASE SET Options](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#page_verify).

> **Important**
> When a user or system database is upgraded to SQL Server 2005 (9.x) or later, the [PAGE_VERIFY](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#page_verify) value (`NONE` or `TORN_PAGE_DETECTION`) is retained. We highly recommend that you use `CHECKSUM`. `TORN_PAGE_DETECTION` might use fewer resources, but provides a minimal subset of the `CHECKSUM` protection.
