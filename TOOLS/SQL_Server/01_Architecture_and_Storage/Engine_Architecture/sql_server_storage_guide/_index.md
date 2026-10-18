---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/sql_server_storage_guide"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server I/O fundamentals

**Learn page, split into 10 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how storage choice and caching affect SQL Server performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server on Azure Virtual Machines](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The primary purpose of a SQL Server database is to store and retrieve data, so intensive disk input/output (I/O) is a core characteristic of the Database Engine. Because disk I/O operations can consume many resources and take a relatively long time to finish, SQL Server focuses on making I/O highly efficient.

Storage subsystems for SQL Server are available in multiple form factors, including mechanical drives and solid-state storage. This article provides details on how to use drive caching principles to improve Database Engine I/O.

SQL Server requires that systems support *guaranteed delivery to stable media* as outlined under the [SQL Server I/O Reliability Program Requirements](https://download.microsoft.com/download/f/1/e/f1ecc20c-85ee-4d73-baba-f87200e8dbc2/sql_server_io_reliability_program_review_requirements.pdf).

This requirement includes, but isn't limited to, the following conditions:

- [Windows Hardware Compatibility Program](https://learn.microsoft.com/en-us/windows-hardware/design/compatibility/)
- Write ordering
- Caching stability
- No data rewrites

Systems that meet these requirements support SQL Server database storage. Systems don't have to be listed on SQL Server storage solutions programs, but they must guarantee that the requirements are met.

## Sections (read in order)

1. [Disk I/O](<01_Disk_I_O.md>)
2. [Write caching in storage controllers](<02_Write_caching_in_storage_controlle.md>)
3. [Write-ahead logging](<03_Write_ahead_logging.md>)
4. [Transactional integrity and SQL Server recovery](<04_Transactional_integrity_and_SQL_Se.md>)
5. [On-disk write caching risks](<05_On_disk_write_caching_risks.md>)
6. [Use storage caches with SQL Server](<06_Use_storage_caches_with_SQL_Server.md>)
7. [Storage considerations](<07_Storage_considerations.md>)
8. [Cache considerations and SQLIOSim](<08_Cache_considerations_and_SQLIOSim.md>)
9. [Support for I/O issues](<09_Support_for_I_O_issues.md>)
10. [File system configuration](<10_File_system_configuration.md>)
