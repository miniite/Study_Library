---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/thread_and_task_architecture_guide"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Thread and task architecture guide

**Learn page, split into 11 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about thread and task architecture in SQL Server, including task scheduling, and the best practices for using computers with more than 64 CPUs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

## Sections (read in order)

1. [Operating system task scheduling](<01_Operating_system_task_scheduling.md>)
2. [SQL Server task scheduling](<02_SQL_Server_task_scheduling.md>)
3. [SQL Server task scheduling - Tasks](<03_SQL_Server_task_scheduling_Tasks.md>)
4. [SQL Server task scheduling - Workers](<04_SQL_Server_task_scheduling_Workers.md>)
5. [SQL Server task scheduling - Schedulers](<05_SQL_Server_task_scheduling_Schedul.md>)
6. [SQL Server task scheduling - Schedule of parallel tasks](<06_SQL_Server_task_scheduling_Schedul.md>)
7. [SQL Server task scheduling - Threads allocation to CPUs](<07_SQL_Server_task_scheduling_Threads.md>)
8. [SQL Server task scheduling - Use of the lightweight pooling option](<08_SQL_Server_task_scheduling_Use_of.md>)
9. [Thread and fiber execution](<09_Thread_and_fiber_execution.md>)
10. [Hot add CPU](<10_Hot_add_CPU.md>)
11. [Best practices for running SQL Server on computers that have more than 64 CPUs](<11_Best_practices_for_running_SQL_Ser.md>)
