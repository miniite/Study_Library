---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/04_Lock_granularity_and_hierarchies"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Lock granularity and hierarchies

[← Locking in the Database Engine](<03_Locking_in_the_Database_Engine.md>) · [Lock modes →](<05_Lock_modes.md>) · section 4/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Database Engine has multigranular locking that allows different types of resources to be locked by a transaction. To minimize the cost of locking, the Database Engine locks resources automatically at a level appropriate to the task. Locking at a smaller granularity, such as rows, increases concurrency but has a higher overhead because more locks must be held if many rows are locked. Locking at a larger granularity, such as tables, are expensive in terms of concurrency because locking an entire table restricts access to any part of the table by other transactions. However, it has a lower overhead because fewer locks are being maintained.

The Database Engine often has to acquire locks at multiple levels of granularity to fully protect a resource. This group of locks at multiple levels of granularity is called a lock hierarchy. For example, to fully protect a read of an index, an instance of the Database Engine might have to acquire shared locks on rows and intent shared locks on the pages and table.

The following table shows the resources that the Database Engine can lock.

| Resource | Description |
| --- | --- |
| `RID` | A row identifier used to lock a single row within a heap. |
| `KEY` | A row lock to lock a single row in a B-tree index. |
| `PAGE` | An 8 kilobyte (KB) page in a database, such as data or index pages. |
| `EXTENT` | A contiguous group of eight pages, such as data or index pages. |
| `HoBT` <sup>1</sup> | A heap or B-tree. A lock protecting a B-tree (index) or the heap data pages in a table that doesn't have a clustered index. |
| `TABLE` <sup>1</sup> | The entire table, including all data and indexes. |
| `FILE` | A database file. |
| `APPLICATION` | An application-specified resource. |
| `METADATA` | Metadata locks. |
| `ALLOCATION_UNIT` | An allocation unit. |
| `DATABASE` | The entire database. |
| `XACT` <sup>2</sup> | Transaction ID (TID) lock used in [Optimized locking](<../../Optimized_Locking/optimized_locking/_index.md>). For more information, see [Transaction ID (TID) locking](<../../Optimized_Locking/optimized_locking/05_Transaction_ID_TID_locking.md#transaction-id-tid-locking>). |

<sup>1</sup> `HoBT` and `TABLE` locks can be affected by the `LOCK_ESCALATION` option of [ALTER TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql).

<sup>2</sup> Additional locking resources are available for `XACT` lock resources. For more information, see [Diagnostic additions for optimized locking](<../../Optimized_Locking/optimized_locking/07_Diagnostic_additions_for_optimized.md#diagnostic-additions-for-optimized-locking>).

<a id="lock_modes"></a>
