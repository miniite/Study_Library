---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/thread_and_task_architecture_guide/08_SQL_Server_task_scheduling_Use_of"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Thread and task architecture guide - SQL Server task scheduling - Use of the lightweight pooling option

[← SQL Server task scheduling - Threads allocation to CPUs](<07_SQL_Server_task_scheduling_Threads.md>) · [Thread and fiber execution →](<09_Thread_and_fiber_execution.md>) · section 8/11 of [Thread and task architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - Learn about thread and task architecture in SQL Server, including task scheduling, and the best practices for using computers with more than 64 CPUs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> Starting with SQL Server 2025 (17.x), the **fiber mode** feature enabled by the `lightweight pooling` option is deprecated, and is planned for removal in a future version of SQL Server. Because of known stability and compatibility issues, Microsoft recommends that you avoid using this feature in any version of SQL Server.

The overhead involved in switching thread contexts may not be very large. Most instances of SQL Server don't see any performance differences between setting the **lightweight pooling** option to 0 or 1. The only instances of SQL Server that might benefit from [lightweight pooling](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/lightweight-pooling-server-configuration-option) are those that run on a computer having the following characteristics:

- A large multi-CPU server
- All the CPUs are running near maximum capacity
- There is a high level of context switching

These systems may see a small increase in performance if the lightweight pooling value is set to 1.

> **Important**
> Do not use fiber mode scheduling for routine operation. This can decrease performance by inhibiting the regular benefits of context switching, and because some components of SQL Server cannot function correctly in fiber mode. For more information, see [lightweight pooling](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/lightweight-pooling-server-configuration-option).
