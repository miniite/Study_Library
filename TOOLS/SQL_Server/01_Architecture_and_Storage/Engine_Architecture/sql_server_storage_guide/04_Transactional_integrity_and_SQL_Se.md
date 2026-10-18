---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/sql_server_storage_guide/04_Transactional_integrity_and_SQL_Se"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server I/O fundamentals - Transactional integrity and SQL Server recovery

[← Write-ahead logging](<03_Write_ahead_logging.md>) · [On-disk write caching risks →](<05_On_disk_write_caching_risks.md>) · section 4/10 of [SQL Server I/O fundamentals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Learn how storage choice and caching affect SQL Server performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Transactional integrity is one of the fundamental concepts of a relational database system. Transactions are atomic units of work that are either fully applied or fully rolled back. The SQL Server write-ahead transaction log plays a vital role in implementing transactional integrity.

Any relational database system must also handle a concept closely related to transactional integrity: recovery from unplanned system failure. Several nonideal, real-world effects can cause this failure. On many database management systems, system failure can result in a lengthy, human-directed manual recovery process.

In contrast, the SQL Server recovery mechanism is automatic and operates without human intervention. For example, SQL Server could be supporting a mission-critical production application, and experience a system failure due to a momentary power fluctuation. Upon restoration of power, the server hardware restarts, networking software loads and initializes, and SQL Server restarts. As SQL Server initializes, it automatically runs its recovery process based on data in the transaction log. This entire process occurs without human intervention. When client workstations restart, users find all of their data present, up to the last transaction they entered.

Automatic recovery and transactional integrity work together to reduce the time and effort required to restore operations after a failure. If a write caching controller isn't properly designed for use in a data-critical transactional DBMS environment, it can compromise the ability of SQL Server to recover, potentially corrupting the database. This problem can occur if the controller intercepts SQL Server transaction log writes and buffers them in a hardware cache on the controller board, but doesn't preserve these written pages during a system failure.

> **Warning**
> If cached writes are discarded due to a system reset, database corruption can occur even if a UPS is present. Always ensure write caches are backed by battery or equivalent technology to guarantee data persistence.
