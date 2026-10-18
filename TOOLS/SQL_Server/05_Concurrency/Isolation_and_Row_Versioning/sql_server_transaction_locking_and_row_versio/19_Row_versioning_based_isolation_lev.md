---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/19_Row_versioning_based_isolation_lev"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Row versioning-based isolation levels in the Database Engine

[← Lock partitioning](<18_Lock_partitioning.md>) · [Row versioning-based isolation levels in the Database Engine - Behavior when reading data →](<20_Row_versioning_based_isolation_lev.md>) · section 19/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 19/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Starting with SQL Server 2005 (9.x), the Database Engine offers an implementation of an existing transaction isolation level, `READ COMMITTED`, that provides a statement level snapshot using row versioning. Database Engine also offers a transaction isolation level, `SNAPSHOT`, that provides a transaction level snapshot also using row versioning.

Row versioning is a general framework in SQL Server that invokes a copy-on-write mechanism when a row is modified or deleted. This requires that while the transaction is running, the old version of the row must be available for transactions that require an earlier transactionally consistent state. Row versioning is used to implement the following features:

- Build the `inserted` and `deleted` tables in triggers. Any rows modified by the trigger are versioned. This includes the rows modified by the statement that launched the trigger, as well as any data modifications made by the trigger.
- Support Multiple Active Result Sets (MARS). If a MARS session issues a data modification statement (such as `INSERT`, `UPDATE`, or `DELETE`) at a time there's an active result set, the rows affected by the modification statement are versioned.
- Support index operations that specify the `ONLINE` option.
- Support row versioning-based transaction isolation levels:
  - A new implementation of the `READ COMMITTED` isolation level that uses row versioning to provide statement-level read consistency.
  - A new isolation level, `SNAPSHOT`, to provide transaction-level read consistency.

Row versions are stored in a version store. If [accelerated database recovery (ADR)](https://learn.microsoft.com/en-us/sql/relational-databases/accelerated-database-recovery-concepts) is enabled on a database, the version store is created in that database. Otherwise, the version store is created in the `tempdb` database.

The database must have enough space for the version store. When the version store is in `tempdb`, and the `tempdb` database is full, update operations stop generating versions but continue to succeed, but read operations might fail because a particular row version that is needed doesn't exist. This affects operations like triggers, MARS, and online indexing.

When ADR is used and the version store is full, read operations continue to succeed but write operations that generate versions, such as `UPDATE` and `DELETE` fail. `INSERT` operations continue to succeed if the database has sufficient space.

Using row versioning for `READ COMMITTED` and `SNAPSHOT` transactions is a two-step process:

1. Set either or both the `READ_COMMITTED_SNAPSHOT` and `ALLOW_SNAPSHOT_ISOLATION` database options to `ON`.
1. Set the appropriate transaction isolation level in an application:

    - When the `READ_COMMITTED_SNAPSHOT` database option is `ON`, transactions setting the `READ COMMITTED` isolation level use row versioning.
    - When the `ALLOW_SNAPSHOT_ISOLATION` database option is `ON`, transactions can set the `SNAPSHOT` isolation level.

When either `READ_COMMITTED_SNAPSHOT` or `ALLOW_SNAPSHOT_ISOLATION` database option is set to `ON`, the Database Engine assigns a transaction sequence number (XSN) to each transaction that manipulates data using row versioning. Transactions start at the time a `BEGIN TRANSACTION` statement is executed. However, the transaction sequence number starts with the first read or write operation after the `BEGIN TRANSACTION` statement. The transaction sequence number is incremented by one each time it's assigned.

When either the `READ_COMMITTED_SNAPSHOT` or `ALLOW_SNAPSHOT_ISOLATION` database options are set to `ON`, logical copies (versions) are maintained for all data modifications performed in the database. Every time a row is modified by a specific transaction, the instance of the Database Engine stores a version of the previously committed image of the row in the version store. Each version is marked with the transaction sequence number of the transaction that made the change. The versions of modified rows are chained using a link list. The newest row value is always stored in the current database and chained to the versioned rows in the version store.

> **Note**
> For modification of large objects (LOBs), only the changed fragment is copied to the version store.

Row versions are held long enough to satisfy the requirements of transactions running under row versioning-based isolation levels. The Database Engine tracks the earliest useful transaction sequence number and periodically deletes all row versions stamped with transaction sequence numbers that are lower than the earliest useful sequence number.

When both database options are set to `OFF`, only rows modified by triggers or MARS sessions, or read by online index operations, are versioned. Those row versions are released when no longer needed. A background process removes stale row versions.

> **Note**
> For short-running transactions, a version of a modified row might get cached in the buffer pool without getting written to the version store. If the need for the versioned row is short-lived, the row gets dropped from the buffer pool and doesn't incur I/O overhead.
