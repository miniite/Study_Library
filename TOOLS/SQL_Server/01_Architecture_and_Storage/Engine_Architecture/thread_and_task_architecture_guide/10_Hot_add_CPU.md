---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/thread_and_task_architecture_guide/10_Hot_add_CPU"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Thread and task architecture guide - Hot add CPU

[← Thread and fiber execution](<09_Thread_and_fiber_execution.md>) · [Best practices for running SQL Server on computers that have more than 64 CPUs →](<11_Best_practices_for_running_SQL_Ser.md>) · section 10/11 of [Thread and task architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Learn about thread and task architecture in SQL Server, including task scheduling, and the best practices for using computers with more than 64 CPUs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> Starting with SQL Server 2025 (17.x), the hot add CPU feature is deprecated, and is planned for removal in a future version of SQL Server. Because of known stability issues, Microsoft recommends that you avoid using this feature in SQL Server administration in any version of SQL Server.

Hot add CPU is the ability to dynamically add CPUs to a running system. Adding CPUs can occur physically by adding new hardware, logically by online hardware partitioning, or virtually through a virtualization layer.

Requirements for hot add CPU:

- Requires hardware that supports hot add CPU.
- Requires a supported version of Windows Server Datacenter or Enterprise edition. Starting with Windows Server 2012, hot add is supported on Standard edition.
- Requires SQL Server Enterprise edition.
- SQL Server can't be configured to use soft NUMA. For more information about soft NUMA, see [Soft-NUMA (SQL Server)](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/soft-numa-sql-server).

SQL Server doesn't automatically use CPUs after they are added. This prevents SQL Server from using CPUs that might be added for some other purpose. After adding CPUs, execute the [RECONFIGURE](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/reconfigure-transact-sql) statement, so that SQL Server recognizes the new CPUs as available resources.

If the [affinity64 mask](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/affinity64-mask-server-configuration-option) is configured, the affinity64 mask must be modified to use the new CPUs.
