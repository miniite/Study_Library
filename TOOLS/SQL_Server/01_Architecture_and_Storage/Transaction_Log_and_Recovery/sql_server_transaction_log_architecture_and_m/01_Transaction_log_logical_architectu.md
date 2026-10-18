---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Transaction_Log_and_Recovery/sql_server_transaction_log_architecture_and_m/01_Transaction_log_logical_architectu"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Transaction_Log_and_Recovery"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-log-architecture-and-management-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server transaction log architecture and management guide - Transaction log logical architecture

[← overview](<_index.md>) · [Transaction log physical architecture →](<02_Transaction_log_physical_architect.md>) · section 1/10 of [SQL Server transaction log architecture and management guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - The SQL Server transaction log is a critical component. Learn about its architecture and how to manage it.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-log-architecture-and-management-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-log-architecture-and-management-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The SQL Server transaction log operates logically as if the transaction log is a string of log records. Each log record is identified by a *log sequence number* (LSN). Each new log record is written to the logical end of the log with an LSN that is higher than the LSN of the record before it. Log records are stored in a serial sequence as they're created, such that if LSN2 is greater than LSN1, the change described by the log record referred to by LSN2 occurred after the change described by the log record LSN1. Each log record contains the ID of the transaction that it belongs to. For each transaction, all log records associated with the transaction are individually linked in a chain using backward pointers that speed the rollback of the transaction.

The basic structure of an LSN is `[VLF ID:Log Block ID:Log Record ID]`. For more information, see the [VLF](#virtual-log-files-vlfs) and [log block](#log-blocks) sections.

Here's an example of an LSN: `00000031:00000da0:0001`, where `0x31` is the ID of the VLF, `0xda0` is the log block ID, and `0x1` is the first log record in that log block. For examples of LSNs, look at the output of [sys.dm_db_log_info](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-log-info-transact-sql) DMV and examine the `vlf_create_lsn` column.

Log records for data modifications record either the logical operation performed, or they record the before and after images of the modified data. The *before image* is a copy of the data before the operation is performed; the *after image* is a copy of the data after the operation has been performed.

The steps to recover an operation depend on the type of log record:

- Logical operation logged

  - To roll forward the logical operation, the operation is performed again.
  - To roll back the logical operation, the reverse logical operation is performed.

- Before and after image logged

  - To roll forward the operation, the after image is applied.
  - To roll back the operation, the before image is applied.

Many types of operations are recorded in the transaction log. These operations include:

- The start and end of each transaction.

- Every data modification (insert, update, or delete). Modifications include changes by system stored procedures or data definition language (DDL) statements to any table, including system tables.

- Every extent and page allocation or deallocation.

- Creating or dropping a table or index.

Rollback operations are also logged. Each transaction reserves space in the transaction log to make sure that enough log space exists to support a rollback that is caused by either an explicit rollback statement, or if an error is encountered. The amount of space reserved depends on the operations performed in the transaction, but generally it's equal to the amount of space used to log each operation. This reserved space is freed when the transaction is completed.

<a id="minlsn"></a>

The section of the log file from the first log record that must be present for a successful database-wide rollback to the last-written log record is called the active part of the log, *active log*, or *tail of the log*. This is the section of the log required to a full [recovery](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-and-recovery-overview-sql-server#TlogAndRecovery) of the database. No part of the active log can ever be truncated. The log sequence number (LSN) of this first log record is known as the *minimum recovery LSN* (MinLSN). For more information on operations supported by the transaction log, see [The transaction log](https://learn.microsoft.com/en-us/sql/relational-databases/logs/the-transaction-log-sql-server).

Differential and log backups advance the restored database to a later time, which corresponds to a higher LSN.

<a id="physical_arch"></a>
