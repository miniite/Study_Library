---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/12_Lock_escalation_with_optimized_loc"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Lock escalation with optimized locking - Escalation threshold for a Transact-SQL statement

[← Lock escalation with optimized locking - Lock escalation thresholds](<11_Lock_escalation_with_optimized_loc.md>) · [Lock escalation with optimized locking - Escalation threshold for an instance of the Database Engine →](<13_Lock_escalation_with_optimized_loc.md>) · section 12/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When the Database Engine checks for possible escalations at every 1,250 newly acquired locks, a lock escalation will occur if and only if a Transact-SQL statement has acquired at least 5,000 locks on a single reference of a table. Lock escalation is triggered when a Transact-SQL statement acquires at least 5,000 locks on a single reference of a table. For example, lock escalation isn't triggered if a statement acquires 3,000 locks in one index and 3,000 locks in another index of the same table. Similarly, lock escalation isn't triggered if a statement has a self join on a table, and each reference to the table only acquires 3,000 locks in the table.

Lock escalation only occurs for tables that have been accessed at the time the escalation is triggered. Assume that a single `SELECT` statement is a join that accesses three tables in this sequence: `TableA`, `TableB`, and `TableC`. The statement acquires 3,000 row locks in the clustered index for `TableA` and at least 5,000 row locks in the clustered index for `TableB`, but hasn't yet accessed `TableC`. When the Database Engine detects that the statement has acquired at least 5,000 row locks in `TableB`, it attempts to escalate all locks held by the current transaction on `TableB`. It also attempts to escalate all locks held by the current transaction on `TableA`, but since the number of locks on `TableA` is less than 5,000, the escalation won't succeed. No lock escalation is attempted for `TableC` because it hadn't yet been accessed when the escalation occurred.
