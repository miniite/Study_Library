---
id: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking/optimized_locking/01_What_is_optimized_locking"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimized locking - What is optimized locking?

[← overview](<_index.md>) · [Availability →](<02_Availability.md>) · section 1/9 of [Optimized locking](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Learn about the optimized locking enhancement to the database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Optimized locking helps to reduce lock memory as very few locks are held even for large transactions. In addition, optimized locking avoids lock escalations and can avoid certain types of deadlocks. This allows more concurrent access to the table.

Optimized locking is composed of two primary components: **transaction ID (TID) locking** and **lock after qualification (LAQ)**.

- A transaction ID (TID) is a unique identifier of a transaction. Each row is labeled with the last TID that modified it. Instead of potentially many key or row identifier locks, a single lock on the TID is used to protect all modified rows. For more information, see [Transaction ID (TID) locking](#transaction-id-tid-locking).
- Lock after qualification (LAQ) is an optimization that evaluates query predicates using the latest committed version of the row without acquiring a lock, thus improving concurrency. LAQ requires [read committed snapshot isolation (RCSI)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#read_committed_snapshot--on--off-). For more information, see [Lock after qualification (LAQ)](#lock-after-qualification-laq).

For example:

- Without optimized locking, updating 1,000 rows in a table might require 1,000 exclusive (`X`) row locks held until the end of the transaction.
- With optimized locking, updating 1,000 rows in a table might require 1,000 `X` row locks but each lock is released as soon as each row is updated, and only one `X` TID lock is held until the end of the transaction. Because locks are released quickly, lock memory usage is reduced and [lock escalation](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/resolve-blocking-problems-caused-lock-escalation) is much less likely to occur, improving workload concurrency.

> **Note**
> Enabling optimized locking reduces or eliminates row and page locks acquired by the Data Modification Language (DML) statements such as `INSERT`, `UPDATE`, `DELETE`, `MERGE`. It has no effect on other kinds of database and object locks, such as schema locks.
