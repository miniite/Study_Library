---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/thread_and_task_architecture_guide/05_SQL_Server_task_scheduling_Schedul"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Thread and task architecture guide - SQL Server task scheduling - Schedulers

[← SQL Server task scheduling - Workers](<04_SQL_Server_task_scheduling_Workers.md>) · [SQL Server task scheduling - Schedule of parallel tasks →](<06_SQL_Server_task_scheduling_Schedul.md>) · section 5/11 of [Thread and task architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - Learn about thread and task architecture in SQL Server, including task scheduling, and the best practices for using computers with more than 64 CPUs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A *scheduler*, also known as SOS scheduler, manages worker threads that require processing time to carry out work on behalf of tasks. Each scheduler is mapped to an individual processor (CPU). The time a worker can remain active in a scheduler is called the OS quantum, with a maximum of 4 ms. After its quantum time expires, a worker yields its time to other workers that need to access CPU resources, and changes its state. This cooperation between workers to maximize access to CPU resources is called *cooperative scheduling*, also known as non-preemptive scheduling. In turn, the change in worker state is propagated to the task associated with that worker, and to the request associated with the task. For more information about worker states, see [sys.dm_os_workers](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-os-workers-transact-sql). For more information about schedulers, see [sys.dm_os_schedulers](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-os-schedulers-transact-sql).

In summary, a *request* may spawn one or more *tasks* to carry out units of work. Each task is assigned to a *worker thread* who is responsible for completing the task. Each worker thread must be scheduled (placed on a *scheduler*) for active execution of the task.

Consider the following scenario:

- Worker 1 is a long-running task, for example a read query using read-ahead over disk-based tables. Worker 1 finds its required data pages are already in Buffer Pool, so it doesn't have to yield to wait for I/O operations, and can consume its full quantum before yielding.
- Worker 2 is doing shorter sub-millisecond tasks and therefore is required to yield before its full quantum is exhausted.

In this scenario and up to SQL Server 2014 (12.x), Worker 1 is allowed to basically monopolize the scheduler by having more overall quantum time.

Starting with SQL Server 2016 (13.x), cooperative scheduling includes Large Deficit First (LDF) scheduling. With LDF scheduling, quantum usage patterns are monitored and one worker thread doesn't monopolize a scheduler. In the same scenario, Worker 2 is allowed to consume repeated quantum's before Worker 1 is allowed more quantum, therefore preventing Worker 1 from monopolizing the scheduler in an unfriendly pattern.
