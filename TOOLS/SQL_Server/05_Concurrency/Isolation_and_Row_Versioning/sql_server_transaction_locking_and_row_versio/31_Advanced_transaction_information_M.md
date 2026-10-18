---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/31_Advanced_transaction_information_M"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Advanced transaction information - Manage long-running transactions

[← Advanced transaction information - Code efficient transactions](<30_Advanced_transaction_information_C.md>) · [Deadlocks →](<32_Deadlocks.md>) · section 31/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 31/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A *long-running transaction* is an active transaction that hasn't been committed or roll backed in a timely manner. For example, if the beginning and end of a transaction is controlled by the user, a typical cause of a long-running transaction is a user starting a transaction and then leaving while the transaction waits for a response from the user.

A long running transaction can cause serious problems for a database, as follows:

- If a server instance is shut down after an active transaction has performed many uncommitted modifications, the recovery phase of the subsequent restart can take much longer than the time specified by the `recovery interval` server configuration option or by the `ALTER DATABASE ... SET TARGET_RECOVERY_TIME` option. These options control active and indirect checkpoints, respectively. For more information about the types of checkpoints, see [Database checkpoints (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/logs/database-checkpoints-sql-server).

- More importantly, although a waiting transaction might generate very little log, it holds up log truncation indefinitely, causing the transaction log to grow and possibly fill up. If the transaction log fills up, the database can't perform any more writes. For more information, see [SQL Server transaction log architecture and management guide](<../../../01_Architecture_and_Storage/Transaction_Log_and_Recovery/sql_server_transaction_log_architecture_and_m/_index.md>), [Troubleshoot a full transaction log (SQL Server Error 9002)](https://learn.microsoft.com/en-us/sql/relational-databases/logs/troubleshoot-a-full-transaction-log-sql-server-error-9002), and [The transaction log](https://learn.microsoft.com/en-us/sql/relational-databases/logs/the-transaction-log-sql-server).

> **Important**
> In Azure SQL Database, idle transactions (transactions that haven't written to the transaction log for six hours) are automatically terminated to free up resources.

<a id="discovering-long-running-transactions"></a>

#### Discover long-running transactions

To look for long-running transactions, use one of the following:

- `sys.dm_tran_database_transactions`

    This dynamic management view returns information about transactions at the database level. For a long-running transaction, columns of particular interest include the time of the first log record (`database_transaction_begin_time`), the current state of the transaction (`database_transaction_state`), and the log sequence number (LSN) of the *begin* record in the transaction log (`database_transaction_begin_lsn`).

    For more information, see [sys.dm_tran_database_transactions (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-tran-database-transactions-transact-sql).

- `DBCC OPENTRAN`

    This statement lets you identify the user ID of the owner of the transaction, so you can potentially track down the source of the transaction for the appropriate termination (commit or roll back). For more information, see [DBCC OPENTRAN (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-opentran-transact-sql).

<a id="stopping-a-transaction"></a>

#### Terminate a transaction

To terminate a transaction on a specific session, use the `KILL` statement. Use this statement very carefully, however, especially when critical processes are running. For more information, see [KILL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/kill-transact-sql).

<a id="deadlocks"></a>
