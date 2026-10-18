---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Pages_and_Extents/pages_and_extents_architecture_guide/02_Extents"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Pages_and_Extents"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/pages-and-extents-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Page and extent architecture guide - Extents

[← Pages](<01_Pages.md>) · [System pages →](<03_System_pages.md>) · section 2/4 of [Page and extent architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - This guide describes the data structures used by pages and extents in the database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/pages-and-extents-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/pages-and-extents-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An extent is a collection of eight physically contiguous pages. The size of each extent is 64 KiB.

There are two types of extents:

- **Uniform** extents are owned by a single object, for example a single table; all eight pages in the extent can only be used by the owning object.
- **Mixed** extents are shared by up to eight objects. Each of the eight pages in the extent can be owned by a different object.

![Diagram showing uniform and mixed extents.](<../../../_media/extents_6f35b4.svg>)

Up to, and including, SQL Server 2014 (12.x), the Database Engine doesn't allocate uniform extents to tables with small amounts of data. A new heap or index allocates pages from mixed extents. When the heap or index grows to the point that it uses eight pages, it then switches to uniform extents for all subsequent allocations. If you create an index on an existing table that has enough rows to generate eight pages in the index, all allocations to the index are in uniform extents.

Starting with SQL Server 2016 (13.x), the Database Engine uses uniform extents for allocations in a user database and in `tempdb`, except for allocations belonging to the first eight pages of an [IAM chain](#IAM). Allocations in the `master`, `msdb`, and `model` databases still retain the previous behavior.

Up to and including SQL Server 2014 (12.x), you can use trace flag (TF) 1118 to change the default allocation to always use uniform extents. For more information about this trace flag, see [trace flag 1118](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql#tf1118).

Starting with SQL Server 2016 (13.x), TF 1118 has no effect. The functionality provided by TF 1118 earlier is automatically enabled for all user databases and for `tempdb`. For user databases, this behavior can be controlled by the `MIXED_PAGE_ALLOCATION` database option. The default value is `OFF`, which means that uniform extents are used. For more information, see [ALTER DATABASE SET options](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options).

Starting with SQL Server 2012 (11.x), the `sys.dm_db_database_page_allocations` system function can report page allocation information for a database, table, index, and partition.

> **Important**
> The `sys.dm_db_database_page_allocations` system function isn't supported and is subject to change. Compatibility isn't guaranteed.

Starting with SQL Server 2019 (15.x), the [sys.dm_db_page_info](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-page-info-transact-sql) system function returns information about a page in a database. The function returns one row that contains page header data, including the object ID, index ID, and partition ID. In many cases, this function can be used as a supported alternative for the unsupported `DBCC PAGE` command.
