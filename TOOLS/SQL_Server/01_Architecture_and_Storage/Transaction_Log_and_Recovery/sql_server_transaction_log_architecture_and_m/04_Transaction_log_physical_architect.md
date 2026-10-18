---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Transaction_Log_and_Recovery/sql_server_transaction_log_architecture_and_m/04_Transaction_log_physical_architect"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Transaction_Log_and_Recovery"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-log-architecture-and-management-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server transaction log architecture and management guide - Transaction log physical architecture - Log blocks

[← Transaction log physical architecture - Virtual Log Files (VLFs)](<03_Transaction_log_physical_architect.md>) · [Transaction log physical architecture - Circular nature of the transaction log →](<05_Transaction_log_physical_architect.md>) · section 4/10 of [SQL Server transaction log architecture and management guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - The SQL Server transaction log is a critical component. Learn about its architecture and how to manage it.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-log-architecture-and-management-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-log-architecture-and-management-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each VLF contains one or more *log blocks*. Each log block consists of the log records (aligned at a 4-byte boundary). A log block is variable in size and is always an integer multiple of 512 bytes (the minimum sector size SQL Server supports), with a maximum size of 60 KB. A log block is the basic unit of I/O for transaction logging.

In summary, a log block is a container of log records that's used as the basic unit of transaction logging when writing log records to disk.

Each log block within a VLF is uniquely addressed by its *block offset*. The first block always has a block offset that points past the first 8 KB in the VLF.

In general, a VLF is always filled up with log blocks. It's possible that the last log block in a VLF is empty (for example, doesn't contain any log records). This happens when a log record to be written doesn't fit into the current log block and also when the space left on the VLF is insufficient to hold this log record. In this case, an empty log block is created that fills up the VLF. The log record is inserted into the first block on the next VLF.
