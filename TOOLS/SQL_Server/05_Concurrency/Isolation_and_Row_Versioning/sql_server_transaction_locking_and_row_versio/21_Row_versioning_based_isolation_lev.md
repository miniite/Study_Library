---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/21_Row_versioning_based_isolation_lev"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Row versioning-based isolation levels in the Database Engine - Behavior when modifying data

[← Row versioning-based isolation levels in the Database Engine - Behavior when reading data](<20_Row_versioning_based_isolation_lev.md>) · [Row versioning-based isolation levels in the Database Engine - Behavior in summary →](<22_Row_versioning_based_isolation_lev.md>) · section 21/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 21/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The behavior of data writes is different with and without optimized locking enabled.

#### Modify data without optimized locking

In a `READ COMMITTED` transaction using row versioning, the selection of rows to update is done using a blocking scan where an update (`U`) lock is acquired on the data row as data values are read. This is the same as a `READ COMMITTED` transaction that doesn't use row versioning. If the data row doesn't meet the update criteria, the update lock is released on that row and the next row is locked and scanned.

Transactions running under `SNAPSHOT` isolation take an optimistic approach to data modification by acquiring locks on data before performing the modification only to enforce constraints. Otherwise, locks aren't acquired on data until the data is to be modified. When a data row meets the update criteria, the `SNAPSHOT` transaction verifies that the data row hasn't been modified by a concurrent transaction that committed after the `SNAPSHOT` transaction began. If the data row has been modified outside of the `SNAPSHOT` transaction, an update conflict occurs and the `SNAPSHOT` transaction is terminated. The update conflict is handled by the Database Engine and there's no way to disable the update conflict detection.

> **Note**
> Update operations running under `SNAPSHOT` isolation internally execute under `READ COMMITTED` isolation when the `SNAPSHOT` transaction accesses any of the following:
>
> A table with a foreign key constraint.
>
> A table that is referenced in the foreign key constraint of another table.
>
> An indexed view referencing more than one table.
>
> However, even under these conditions the update operation continues to verify that the data hasn't been modified by another transaction. If data has been modified by another transaction, the `SNAPSHOT` transaction encounters an update conflict and is terminated. Update conflicts must be handled and retried by the application.

#### Modify data with optimized locking

With optimized locking enabled and with the `READ_COMMITTED_SNAPSHOT` (RCSI) database option enabled, and using the default `READ COMMITTED` isolation level, readers don't acquire any locks, and writers acquire short duration low-level locks, instead of locks that expire at the end of the transaction.

Enabling RCSI is recommended for most efficiency with optimized locking. When using stricter isolation levels such as `REPEATABLE READ` or `SERIALIZABLE`, the Database Engine holds row and page locks until the end of the transaction, for both readers and writers, resulting in increased blocking and lock memory.

With RCSI enabled, and when using the default `READ COMMITTED` isolation level, writers qualify rows per the predicate based on the latest committed version of the row, without acquiring `U` locks. A query waits only if the row qualifies and there's another active write transaction on that row or page. Qualifying based on the latest committed version and locking only the qualified rows reduces blocking and increases concurrency.

If update conflicts are detected with RCSI and in the default `READ COMMITTED` isolation level, they're handled and retried automatically without any impact to customer workloads.

With optimized locking enabled and when using the `SNAPSHOT` isolation level, the behavior of update conflicts is the same as without optimized locking. Update conflicts must be handled and retried by the application.

> **Note**
> For more information on behavior changes with the lock after qualification (LAQ) feature of optimized locking, see [Query behavior changes with optimized locking and RCSI](<../../Optimized_Locking/optimized_locking/_index.md>).
