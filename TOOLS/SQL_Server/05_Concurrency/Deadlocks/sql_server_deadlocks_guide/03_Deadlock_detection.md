---
id: "TOOLS/SQL_Server/05_Concurrency/Deadlocks/sql_server_deadlocks_guide/03_Deadlock_detection"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Deadlocks"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deadlocks guide - Deadlock detection

[← Resources that can deadlock](<02_Resources_that_can_deadlock.md>) · [Deadlock information tools →](<04_Deadlock_information_tools.md>) · section 3/12 of [Deadlocks guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/12)** - Learn about deadlocks in the SQL Server Database Engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

All of the resources listed in the [Resources that can deadlock](#deadlock_resources) section participate in the Database Engine deadlock detection scheme. Deadlock detection is performed by a lock monitor thread that periodically initiates a search through all of the tasks in an instance of the Database Engine. The following points describe the search process:

- The default interval is 5 seconds.

- If the lock monitor thread finds deadlocks, the deadlock detection interval drops from 5 seconds to as low as 100 milliseconds depending on the frequency of deadlocks.

- If the lock monitor thread stops finding deadlocks, the Database Engine increases the intervals between searches to 5 seconds.

- If a deadlock is detected, it's assumed that the new threads that must wait for a lock are entering the deadlock cycle. The first few lock waits after a deadlock is detected immediately trigger a deadlock search, rather than wait for the next deadlock detection interval. For example, if the current interval is 5 seconds, and a deadlock was just detected, the next lock wait kicks off the deadlock detector immediately. If this lock wait is part of a deadlock, it's detected right away, rather than during the next deadlock search.

The Database Engine typically performs periodic deadlock detection only. Because the number of deadlocks encountered in the system is usually small, periodic deadlock detection helps reduce the overhead of deadlock detection in the system.

When the lock monitor initiates deadlock search for a particular thread, it identifies the resource on which the thread is waiting. The lock monitor then finds the owners for that particular resource and recursively continues the deadlock search for those threads until it finds a cycle. A cycle identified in this manner forms a deadlock.

After a deadlock is detected, the Database Engine ends a deadlock by choosing one of the threads as a deadlock victim. The Database Engine terminates the current batch being executed for the thread, rolls back the transaction of the deadlock victim, and returns error 1205 to the application. Rolling back the transaction for the deadlock victim releases all locks held by the transaction. This allows the transactions of the other threads to become unblocked and continue. The 1205 (deadlock victim) error records information about the type of resources involved in a deadlock.

By default, the Database Engine chooses the transaction running the transaction that is the least expensive to roll back as the deadlock victim. Alternatively, a user can specify the priority of sessions in a deadlock situation using the `SET DEADLOCK_PRIORITY` statement. `DEADLOCK_PRIORITY` can be set to `LOW`, `NORMAL`, or `HIGH`, or alternatively can be set to any integer value in the range from -10 to 10. In certain cases, the Database Engine might opt to alter the deadlock priority for a short duration to achieve better concurrency.

The deadlock priority defaults to `NORMAL`, or 0. If two sessions have different deadlock priorities, the transaction on the session with the lower priority is chosen as the deadlock victim. If both sessions have the same deadlock priority, the transaction that is least expensive to roll back is chosen. If sessions involved in the deadlock cycle have the same deadlock priority and the same cost, a victim is chosen randomly. A task that is rolling back can't be chosen as a deadlock victim.

When working with common language runtime (CLR), the deadlock monitor automatically detects deadlocks for synchronization resources (monitors, reader/writer lock, and thread join) accessed inside managed procedures. However, the deadlock is resolved by throwing an exception in the procedure that was selected to be the deadlock victim. It's important to understand that the exception doesn't automatically release resources currently owned by the victim; the resources must be explicitly released. Consistent with exception behavior, the exception used to identify a deadlock victim can be caught and dismissed.

<a id="deadlock_tools"></a>
