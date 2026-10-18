---
id: "TOOLS/SQL_Server/05_Concurrency/Deadlocks/sql_server_deadlocks_guide/09_Minimize_deadlocks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Deadlocks"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deadlocks guide - Minimize deadlocks

[← Handle deadlocks](<08_Handle_deadlocks.md>) · [Cause a deadlock →](<10_Cause_a_deadlock.md>) · section 9/12 of [Deadlocks guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/12)** - Learn about deadlocks in the SQL Server Database Engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Although deadlocks can't be completely avoided, following certain coding conventions can minimize the chance of generating a deadlock. Minimizing deadlocks can increase transaction throughput and reduce system overhead because fewer transactions are:

- Rolled back, undoing all the work performed by the transaction.
- Resubmitted by applications because they were rolled back when deadlocked.

To help minimize deadlocks:

- Access objects in the same order.
- Avoid user interaction in transactions.
- Keep transactions short and in one batch.
- Avoid higher isolation levels such as `REPEATABLE READ` and `SERIALIZABLE` when not required.
- Use a row versioning-based isolation level.
  - Enable the `READ_COMMITTED_SNAPSHOT` database option to use row versioning for transactions using the `READ COMMITTED` isolation level.
  - Use snapshot isolation transactions.
- Use bound connections.

### Access objects in the same order

If all concurrent transactions access objects in the same order, deadlocks are less likely to occur. For example, if two concurrent transactions obtain a lock on the `Supplier` table and then on the `Part` table, one transaction is blocked on the `Supplier` table until the other transaction is completed. After the first transaction commits or rolls back, the second continues, and a deadlock doesn't occur. Using stored procedures for all data modifications can standardize the order of accessing objects.

![Diagram of a deadlock.](<../../../_media/deadlock_diagram_cd797f.png>)

### Avoid user interaction in transactions

Avoid transactions that include user interaction, because the speed of batches running without user intervention is much faster than the speed at which a user must manually respond to queries, such as replying to a prompt for a parameter requested by an application. This degrades system throughput because any locks held by the transaction are released only when the transaction is committed or rolled back. Even if a deadlock doesn't occur, other transactions accessing the same resources are blocked while waiting for the transaction to complete.

### Keep transactions short and in one batch

A deadlock typically occurs when several long-running transactions execute concurrently in the same database. The longer the transaction, the longer the exclusive or update locks are held, blocking other activity and leading to possible deadlock situations.

Keeping transactions in one batch minimizes network roundtrips during a transaction, reducing possible delays in completing the transaction due to client processing.

### Avoid higher isolation levels

Determine whether a transaction can run at a lower isolation level. Using `READ COMMITTED` allows a transaction to read data previously read (but not modified) by another transaction without waiting for the transaction to complete. `READ COMMITTED` holds shared locks for a shorter duration than a higher isolation level, such as `SERIALIZABLE`. This reduces lock contention.

### Use a row versioning-based isolation level

When the `READ_COMMITTED_SNAPSHOT` database option is set `ON`, a transaction running under the `READ COMMITTED` isolation level uses row versioning rather than shared locks during read operations.

> **Tip**
> Microsoft recommends the row versioning-based `READ COMMITTED` isolation level for all applications, unless an application relies upon the blocking behavior of the lock-based `READ COMMITTED` isolation level.

Snapshot isolation also uses row versioning, which doesn't use shared locks during read operations. Before a transaction can run under snapshot isolation, the `ALLOW_SNAPSHOT_ISOLATION` database option must be set `ON`.

Use row versioning-based isolation levels to minimize deadlocks that can occur between read and write operations.

### Use bound connections

Using bound connections, two or more connections opened by the same application can cooperate with each other. Any locks acquired by the secondary connections are held as if they were acquired by the primary connection, and vice versa. Therefore, they don't block each other.
