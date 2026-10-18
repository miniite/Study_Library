---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/thread_and_task_architecture_guide/03_SQL_Server_task_scheduling_Tasks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Thread and task architecture guide - SQL Server task scheduling - Tasks

[← SQL Server task scheduling](<02_SQL_Server_task_scheduling.md>) · [SQL Server task scheduling - Workers →](<04_SQL_Server_task_scheduling_Workers.md>) · section 3/11 of [Thread and task architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Learn about thread and task architecture in SQL Server, including task scheduling, and the best practices for using computers with more than 64 CPUs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A *task* represents the unit of work that needs to be completed to fulfill the request. One or more tasks can be assigned to a single request.

- Parallel requests have several active tasks that are executed concurrently instead of serially, with one *parent task* (or coordinating task) and multiple *child tasks*. An execution plan for a parallel request may have serial branches - areas of the plan with operators that don't execute in parallel. The parent task is also responsible for executing those serial operators.
- Serial requests only have one active task at any given point in time during execution.
Tasks exist in various states throughout their lifetime. For more information about task states, see [sys.dm_os_tasks](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-os-tasks-transact-sql). Tasks in SUSPENDED state are waiting on resources required to execute the task to become available. For more information about waiting tasks, see [sys.dm_os_waiting_tasks](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-os-waiting-tasks-transact-sql).
