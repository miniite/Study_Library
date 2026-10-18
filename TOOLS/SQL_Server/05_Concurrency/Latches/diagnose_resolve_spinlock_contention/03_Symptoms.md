---
id: "TOOLS/SQL_Server/05_Concurrency/Latches/diagnose_resolve_spinlock_contention/03_Symptoms"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Latches"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-spinlock-contention"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose and resolve spinlock contention on SQL Server - Symptoms

[← Symptoms and causes of spinlock contention](<02_Symptoms_and_causes_of_spinlock_co.md>) · [Typical scenarios →](<04_Typical_scenarios.md>) · section 3/10 of [Diagnose and resolve spinlock contention on SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - This article is an in-depth look at diagnosing and resolving spinlock contention in SQL Server. This article was originally published by the SQLCAT team at Microsoft.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-spinlock-contention](https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-spinlock-contention); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On any busy high concurrency system, it's normal to see active contention on frequently accessed structures that are protected by spinlocks. This usage is only considered problematic when contention introduces significant CPU overhead. Spinlock statistics are exposed by the `sys.dm_os_spinlock_stats` Dynamic Management View (DMV) within SQL Server. For example, this query yields the following output:

> **Note**
> More details about interpreting the information returned by this DMV is discussed later in this article.

```sql
SELECT *
FROM sys.dm_os_spinlock_stats
ORDER BY spins DESC;
```

![Screenshot showing `sys.dm_os_spinlock_stats` output.](<../../../_media/image4_e4d731.png>)

The statistics exposed by this query are described as follows:

| Column | Description |
| --- | --- |
| **Collisions** | This value is incremented each time a thread is blocked from accessing a resource protected by a spinlock. |
| **Spins** | This value is incremented for each time a thread executes a loop while waiting for a spinlock to become available. This is a measure of the amount of work a thread does while it's trying to acquire a resource. |
| **Spins_per_collision** | Ratio of spins per collision. |
| **Sleep time** | Related to back-off events; not relevant to techniques described in this article however. |
| **Backoffs** | Occurs when a "spinning" thread that is attempting to access a held resource has determined that it needs to allow other threads on the same CPU to execute. |

For purposes of this discussion, statistics of particular interest are the number of collisions, spins, and backoff events that occur within a specific period when the system is under heavy load. When a thread attempts to access a resource protected by a spinlock, a collision occurs. When a collision occurs, the collision count is incremented and the thread will begin to spin in a loop and periodically check if the resource is available. Each time the thread spins (loops) the spin count is incremented.

Spins per collision is a measure of the amount of spins occurring while a spinlock is being held by a thread, and tells you how many spins are occurring while threads are holding the spinlock. For example, small spins per collision and high collision count means there's a small amount of spins occurring under the spinlock and there are many threads contending for it. A large amount of spins means the time spent spinning in the spinlock code relatively long lived (that is, the code is going over a large number of entries in a hash bucket). As contention increases (thus increasing collision count), the number of spins also increases.

Backoffs can be thought of in a similar fashion to spins. By design, to avoid excessive CPU waste, spinlocks don't continue spinning indefinitely until they can access a held resource. To ensure a spinlock doesn't excessively use CPU resources, spinlocks back off, or stop spinning and "sleep". Spinlocks back off regardless of whether they ever obtain ownership of the target resource. This is done to allow other threads to be scheduled on the CPU in the hope that this allows more productive work to happen. Default behavior for the engine is to spin for a constant time interval first before performing a backoff. Attempting to obtain a spinlock requires that a state of cache concurrency is maintained, which is a CPU intensive operation relative to the CPU cost of spinning. Therefore, attempts to obtain a spinlock are performed sparingly and not performed each time a thread spins. In SQL Server certain spinlock types (for example, `LOCK_HASH`) were improved by utilizing an exponentially increasing interval between attempts to acquire the spinlock (up to a certain limit), which often reduces the effect on CPU performance.

The following diagram provides a conceptual view of the spinlock algorithm:

![Diagram showing a conceptual view of the spinlock algorithm.](<../../../_media/image5_65bd72.png>)
