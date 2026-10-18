---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Transaction_Log_and_Recovery/sql_server_transaction_log_architecture_and_m/07_Write_ahead_transaction_log"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Transaction_Log_and_Recovery"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-log-architecture-and-management-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server transaction log architecture and management guide - Write-ahead transaction log

[← Transaction log physical architecture - Log truncation](<06_Transaction_log_physical_architect.md>) · [Transaction log backups →](<08_Transaction_log_backups.md>) · section 7/10 of [SQL Server transaction log architecture and management guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - The SQL Server transaction log is a critical component. Learn about its architecture and how to manage it.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-log-architecture-and-management-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-log-architecture-and-management-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes the role of the write-ahead transaction log in recording data modifications to disk. SQL Server uses a write-ahead logging (WAL) algorithm, which guarantees that no data modifications are written to disk before the associated log record is written to disk. This maintains the ACID properties for a transaction.

For more information about WAL, see [SQL Server I/O fundamentals](<../../Engine_Architecture/sql_server_storage_guide/03_Write_ahead_logging.md#write-ahead-logging>).

To understand how write-ahead logging works in relation to the transaction log, it's important for you to know how modified data is written to disk. SQL Server maintains a buffer cache (also called a buffer pool) into which it reads data pages when data must be retrieved. When a page is modified in the buffer cache, it isn't immediately written back to disk; instead, the page is marked as *dirty*. A data page can have more than one logical write made before it's physically written to disk. For each logical write, a transaction log record is inserted in the log cache that records the modification. The log records must be written to disk before the associated dirty page is removed from the buffer cache and written to disk. The checkpoint process periodically scans the buffer cache for buffers with pages from a specified database and writes all dirty pages to disk. Checkpoints save time during a later recovery by creating a point at which all dirty pages are guaranteed to have been written to disk.

Writing a modified data page from the buffer cache to disk is called flushing the page. SQL Server has logic that prevents a dirty page from being flushed before the associated log record is written. Log records are written to disk when the log buffers are flushed. This happens whenever a transaction commits or the log buffers become full.

<a id="Backups"></a>
