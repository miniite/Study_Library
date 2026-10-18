---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/thread_and_task_architecture_guide/09_Thread_and_fiber_execution"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Thread and task architecture guide - Thread and fiber execution

[← SQL Server task scheduling - Use of the lightweight pooling option](<08_SQL_Server_task_scheduling_Use_of.md>) · [Hot add CPU →](<10_Hot_add_CPU.md>) · section 9/11 of [Thread and task architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Learn about thread and task architecture in SQL Server, including task scheduling, and the best practices for using computers with more than 64 CPUs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Microsoft Windows uses a numeric priority system that ranges from 1 through 31 to schedule threads for execution. Zero is reserved for operating system use. When several threads are waiting to execute, Windows dispatches the thread with the highest priority.

By default, each instance of SQL Server is a priority of 7, which is referred to as the normal priority. This default gives SQL Server threads a high enough priority to obtain sufficient CPU resources without adversely affecting other applications.

> **Important**
> This feature will be removed in a future version of SQL Server. Avoid using this feature in new development work, and plan to modify applications that currently use this feature.

The [priority boost](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-priority-boost-server-configuration-option) configuration option can be used to increase the priority of the threads from an instance of SQL Server to 13. This is referred to as high priority. This setting gives SQL Server threads a higher priority than most other applications. Thus, SQL Server threads will generally be dispatched whenever they are ready to run and are not preempted by threads from other applications. This can improve performance when a server is running only instances of SQL Server and no other applications. However, if a memory-intensive operation occurs in SQL Server, however, other applications aren't likely to have a high-enough priority to preempt the SQL Server thread.

If you are running multiple instances of SQL Server on a computer, and turn on priority boost for only some of the instances, the performance of any instances running at normal priority can be adversely affected. Also, the performance of other applications and components on the server can decline if priority boost is turned on. Therefore, it should only be used under tightly controlled conditions.
