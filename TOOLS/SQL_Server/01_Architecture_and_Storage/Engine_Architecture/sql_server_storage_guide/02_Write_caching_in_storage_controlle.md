---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/sql_server_storage_guide/02_Write_caching_in_storage_controlle"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server I/O fundamentals - Write caching in storage controllers

[← Disk I/O](<01_Disk_I_O.md>) · [Write-ahead logging →](<03_Write_ahead_logging.md>) · section 2/10 of [SQL Server I/O fundamentals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Learn how storage choice and caching affect SQL Server performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

I/O transfers that don't use a cache can take much longer on mechanical drives because of hard drive spin rates, the mechanical time needed to move the drive heads, and other limiting factors. SQL Server installations target systems that provide caching controllers. These controllers disable the on-disk caches and provide stable media caches to satisfy SQL Server I/O requirements. They avoid performance problems related to storage seek and write times by using the various optimizations of the caching controller.

> **Note**
> Some storage vendors use persistent memory (PMEM) as storage rather than a cache, which can improve overall performance. For more information, see [Configure persistent memory (PMEM) for SQL Server on Windows](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-persistent-memory) and [Configure persistent memory (PMEM) for SQL Server on Linux](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-configure-pmem).

Use of a write caching (also called write-back caching) storage controller can improve SQL Server performance. Write caching controllers and storage subsystems are safe for SQL Server, if they're designed for use in a data-critical transactional database management system (DBMS) environment. These design features must preserve cached data if a system failure occurs. Using an external uninterruptible power supply (UPS) to achieve this protection is generally not sufficient, because failure modes that are unrelated to power can occur.

> **Important**
> SQL Server depends on *guaranteed delivery to stable media* for transactional integrity and recovery. Unsafe caching that doesn't ensure preservation of data across failures can corrupt databases, regardless of the consistency of transaction log writes. Always verify that any write-caching mechanism provides full durability guarantees.

Caching controllers and storage subsystems can be safe for use by SQL Server. Most new purpose-built server platforms that incorporate these controllers are safe. However, you should check with your hardware vendor to be sure that the storage subsystem was tested and approved for use in a data-critical transactional relational database management system (RDBMS) environment.

### Cache subsystem safety guidelines

Write-back caching controllers can improve performance if they meet specific safety requirements:

- Include battery-backed cache or nonvolatile memory, such as NVDIMM or super-capacitor-backed flash.
- Be certified by the vendor for data-critical OLTP database environments.
- Provide protection that covers all failure conditions, not just power loss.

> **Important**
> Don't rely on an external UPS alone. Faults unrelated to power, such as firmware bugs or hardware failure, can still lead to cache loss.
