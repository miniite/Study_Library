---
id: "TOOLS/SQL_Server/05_Concurrency/Deadlocks/sql_server_deadlocks_guide/01_Understand_deadlocks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Deadlocks"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deadlocks guide - Understand deadlocks

[← overview](<_index.md>) · [Resources that can deadlock →](<02_Resources_that_can_deadlock.md>) · section 1/12 of [Deadlocks guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/12)** - Learn about deadlocks in the SQL Server Database Engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A deadlock occurs when two or more tasks permanently block each other by each task having a lock on a resource that the other tasks are trying to lock. For example:

- Transaction A acquires a shared lock on row 1.

- Transaction B acquires a shared lock on row 2.

- Transaction A now requests an exclusive lock on row 2, and is blocked until transaction B finishes and releases the shared lock it has on row 2.

- Transaction B now requests an exclusive lock on row 1, and is blocked until transaction A finishes and releases the shared lock it has on row 1.

Transaction A can't complete until transaction B completes, but transaction B is blocked by transaction A. This condition is also called a cyclic dependency: Transaction A has a dependency on transaction B, and transaction B closes the circle by having a dependency on transaction A.

Both transactions in a deadlock wait forever, unless the deadlock is broken by an external process. The Database Engine deadlock monitor periodically checks for tasks that are in a deadlock. If the monitor detects a cyclic dependency, it chooses one of the tasks as a victim and terminates its transaction with an error. This allows the other task to complete its transaction. The application with the transaction that terminated with an error can retry the transaction, which usually completes after the other deadlocked transaction finishes.

Deadlocking is often confused with normal blocking. When a transaction requests a lock on a resource locked by another transaction, the requesting transaction waits until the lock is released. By default, transactions in the Database Engine don't time out, unless `LOCK_TIMEOUT` is set. The requesting transaction is blocked, not deadlocked, because the requesting transaction hasn't done anything to block the transaction owning the lock. Eventually, the owning transaction completes and releases the lock, and then the requesting transaction is granted the lock and proceeds. Deadlocks are resolved almost immediately, whereas blocking can, in theory, persist indefinitely. Deadlocks are sometimes called a deadly embrace.

A deadlock can occur on any system with multiple threads, not just on a relational database management system, and can occur for resources other than locks on database objects. For example, a thread in a multithreaded operating system might acquire one or more resources, such as blocks of memory. If the resource being acquired is currently owned by another thread, the first thread might have to wait for the owning thread to release the target resource. The waiting thread is said to have a dependency on the owning thread for that particular resource. In an instance of the Database Engine, sessions can deadlock when acquiring non-database resources, such as memory or threads.

![Diagram showing a transaction deadlock.](<../../../_media/deadlock_5ca012.png>)

In the illustration, transaction T1 has a dependency on transaction T2 for the `Part` table lock resource. Similarly, transaction T2 has a dependency on transaction T1 for the `Supplier` table lock resource. Because these dependencies form a cycle, there's a deadlock between transactions T1 and T2.

Here's a more general illustration of a deadlock:

![Diagram showing the tasks in a deadlock state.](<../../../_media/task_deadlock_state_4e227e.png>)

- Task T1 has a lock on resource R1 (indicated by the arrow from R1 to T1), and has requested a lock on resource R2 (indicated by the arrow from T1 to R2).

- Task T2 has a lock on resource R2 (indicated by the arrow from R2 to T2), and has requested a lock on resource R1 (indicated by the arrow from T2 to R1).

- Because neither task can continue until a resource is available and neither resource can be released until a task continues, a deadlock state exists.

> **Note**
> The Database Engine automatically detects deadlock cycles. It chooses one of the transactions as a deadlock victim and terminates it with an error to break the deadlock.

<a id="deadlock_resources"></a>
