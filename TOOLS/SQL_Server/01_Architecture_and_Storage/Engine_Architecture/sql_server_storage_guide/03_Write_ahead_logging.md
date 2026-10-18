---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/sql_server_storage_guide/03_Write_ahead_logging"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server I/O fundamentals - Write-ahead logging

[← Write caching in storage controllers](<02_Write_caching_in_storage_controlle.md>) · [Transactional integrity and SQL Server recovery →](<04_Transactional_integrity_and_SQL_Se.md>) · section 3/10 of [SQL Server I/O fundamentals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Learn how storage choice and caching affect SQL Server performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server data modification statements generate logical page writes. You can picture this stream of writes as going to two places: the log and the database itself. For performance reasons, SQL Server defers writes to the database through its own cache buffer system. The system only momentarily defers writes to the log until `COMMIT` time. It doesn't cache these writes in the same way as data writes. Because log writes for a given page always come before the page's data writes, the log is sometimes referred to as a *write-ahead log* (WAL).

SQL Server maintains the [atomicity, consistency, isolation, and durability (ACID) properties of transactions](<../../../05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/01_Transaction_basics.md#transaction-basics>) through the WAL protocol.

### Write-ahead logging (WAL) protocol

The term *protocol* is an excellent way to describe WAL. The WAL used by SQL Server is known as ARIES (Algorithm for Recovery and Isolation Exploiting Semantics). For more information, see [Manage accelerated database recovery](https://learn.microsoft.com/en-us/sql/relational-databases/accelerated-database-recovery-management).

It's a specific and defined set of implementation steps necessary to ensure that data is stored and exchanged properly and can be recovered to a known state in the event of a failure. Just as a network contains a defined protocol to exchange data in a consistent and protected manner, so too does the WAL describe the protocol to protect data. All versions of SQL Server open the log and data files using the Win32 `CreateFile` function. The `dwFlagsAndAttributes` member includes the `FILE_FLAG_WRITE_THROUGH` option when opened by SQL Server.

### FILE_FLAG_WRITE_THROUGH

SQL Server creates its database files using the `FILE_FLAG_WRITE_THROUGH` flag. This option instructs the system to write through any intermediate cache and go directly to storage. The system can still cache write operations, but it can't lazily flush them. For more information, see [CreateFileA](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilea).

The `FILE_FLAG_WRITE_THROUGH` option ensures that when a write operation returns successful completion, the data is correctly stored in stable storage. This feature aligns with the Write-Ahead Logging (WAL) protocol specification to ensure data integrity. Many storage devices (NVMe, PCIe, SATA, ATA, SCSI, and IDE-based) contain onboard caches of 512 KB, 1 MB, and larger. Storage caches usually rely on a capacitor and not a battery-backed solution. These caching mechanisms can't guarantee writes across a power cycle or similar failure point. They only guarantee the completion of the sector write operations. As the storage devices continue to grow in size, the caches become larger, and they can expose larger amounts of data during a failure.

For more information on FUA support by Linux distribution and its effect on SQL Server, see [SQL Server On Linux: Forced Unit Access (FUA) Internals](https://techcommunity.microsoft.com/blog/sqlserver/sql-server-on-linux-forced-unit-access-fua-internals/3199102).
