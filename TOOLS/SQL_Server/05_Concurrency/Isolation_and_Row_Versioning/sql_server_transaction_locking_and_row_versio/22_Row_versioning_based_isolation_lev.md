---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/22_Row_versioning_based_isolation_lev"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Row versioning-based isolation levels in the Database Engine - Behavior in summary

[← Row versioning-based isolation levels in the Database Engine - Behavior when modifying data](<21_Row_versioning_based_isolation_lev.md>) · [Row versioning-based isolation levels in the Database Engine - Row versioning resource usage →](<23_Row_versioning_based_isolation_lev.md>) · section 22/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 22/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table summarizes the differences between `SNAPSHOT` isolation and `READ COMMITTED` isolation using row versioning.

| Property | `READ COMMITTED` isolation level using row versioning | `SNAPSHOT` isolation level |
| --- | --- | --- |
| The database option that must be set to `ON` to enable the required support. | `READ_COMMITTED_SNAPSHOT` | `ALLOW_SNAPSHOT_ISOLATION` |
| How a session requests the specific type of row versioning. | Use the default `READ COMMITTED` isolation level, or run the `SET TRANSACTION ISOLATION LEVEL` statement to specify the `READ COMMITTED` isolation level. This can be done after the transaction starts. | Requires the execution of `SET TRANSACTION ISOLATION LEVEL` to specify the `SNAPSHOT` isolation level before the start of the transaction. |
| The version of data read by statements. | All data that was committed before the start of each statement. | All data that was committed before the start of each transaction. |
| How updates are handled. | **Without optimized locking:** Reverts from row versions to actual data to select rows to update and uses update locks on the data rows selected. Acquires exclusive locks on actual data rows to be modified. No update conflict detection.<br /><br />**With optimized locking:** Rows are selected based on the last committed version without any locks being acquired. If rows qualify for the update, exclusive row or page locks are acquired. If update conflicts are detected, they're handled and retried automatically. | Uses row versions to select rows to update. Tries to acquire an exclusive lock on the actual data row to be modified, and if the data has been modified by another transaction, an update conflict occurs and the snapshot transaction is terminated. |
| Update conflict detection | **Without optimized locking:** None.<br /><br />**With optimized locking:** If update conflicts are detected, they're handled and retried automatically. | Integrated support. Can't be disabled. |
