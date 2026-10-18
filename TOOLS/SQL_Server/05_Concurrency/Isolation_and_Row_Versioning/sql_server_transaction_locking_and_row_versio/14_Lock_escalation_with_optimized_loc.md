---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/14_Lock_escalation_with_optimized_loc"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Lock escalation with optimized locking - Lock escalation with mixed lock types

[← Lock escalation with optimized locking - Escalation threshold for an instance of the Database Engine](<13_Lock_escalation_with_optimized_loc.md>) · [Lock escalation with optimized locking - Reduce locking and lock escalation →](<15_Lock_escalation_with_optimized_loc.md>) · section 14/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When lock escalation occurs, the lock selected for the heap or index is strong enough to meet the requirements of the most restrictive lower level lock.

For example, assume a session:

- Begins a transaction.
- Updates a table containing a clustered index.
- Issues a `SELECT` statement that references the same table.

The `UPDATE` statement acquires these locks:

- Exclusive (`X`) locks on the updated data rows.
- Intent exclusive (`IX`) locks on the clustered index pages containing those rows.
- An `IX` lock on the clustered index and another on the table.

The `SELECT` statement acquires these locks:

- Shared (`S`) locks on all data rows it reads, unless the row is already protected by an `X` lock from the `UPDATE` statement.
- Intent Shared (`IS`) locks on all clustered index pages containing those rows, unless the page is already protected by an `IX` lock.
- No lock on the clustered index or table because they're already protected by `IX` locks.

If the `SELECT` statement acquires enough locks to trigger lock escalation and the escalation succeeds, the `IX` lock on the table is converted to an `X` lock, and all the row, page, and index locks are released. Both the updates and reads are protected by the `X` lock on the table.

<a id="reducing-locking-and-escalation"></a>
