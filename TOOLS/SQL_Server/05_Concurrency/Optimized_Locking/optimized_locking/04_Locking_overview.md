---
id: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking/optimized_locking/04_Locking_overview"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimized locking - Locking overview

[← Enable and disable](<03_Enable_and_disable.md>) · [Transaction ID (TID) locking →](<05_Transaction_ID_TID_locking.md>) · section 4/9 of [Optimized locking](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Learn about the optimized locking enhancement to the database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This is a short summary of the behavior when optimized locking isn't enabled. For more information, review the [Transaction locking and row versioning guide](<../../Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/_index.md>).

In the database engine, locking is a mechanism that prevents multiple transactions from updating the same data simultaneously in order to guarantee the [ACID](<../../Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/_index.md>) properties of transactions.

When a transaction needs to modify data, it requests a lock on the data. The lock is granted if no other conflicting locks are held on the data, and the transaction can proceed with the modification. If another conflicting lock is held on the data, the transaction must wait for the lock to be released before it can proceed.

When multiple transactions attempt to access the same data concurrently, the database engine must resolve potentially complex conflicts with concurrent reads and writes. Locking is one of the mechanisms by which the engine can provide the semantics for the ANSI SQL transaction [isolation levels](<../../Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/02_Locking_and_row_versioning_basics.md#isolation-levels-in-the-database-engine>). Although locking in databases is essential, reduced concurrency, deadlocks, complexity, and lock overhead can affect performance and scalability.
