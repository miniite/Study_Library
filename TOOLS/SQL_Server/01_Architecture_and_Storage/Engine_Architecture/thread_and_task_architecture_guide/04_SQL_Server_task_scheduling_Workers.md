---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/thread_and_task_architecture_guide/04_SQL_Server_task_scheduling_Workers"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Thread and task architecture guide - SQL Server task scheduling - Workers

[← SQL Server task scheduling - Tasks](<03_SQL_Server_task_scheduling_Tasks.md>) · [SQL Server task scheduling - Schedulers →](<05_SQL_Server_task_scheduling_Schedul.md>) · section 4/11 of [Thread and task architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Learn about thread and task architecture in SQL Server, including task scheduling, and the best practices for using computers with more than 64 CPUs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A SQL Server *worker thread*, also known as worker or thread, is a logical representation of an operating system thread. When executing *serial requests*, the SQL Server Database Engine spawns a worker to execute the active task (1:1). When executing *parallel requests* in [row mode](<../../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/01_Execution_modes.md#execution-modes>), the SQL Server Database Engine assigns a worker to coordinate the child workers responsible for completing tasks assigned to them (also 1:1), called the *parent thread* (or coordinating thread). The parent thread has a parent task associated with it. The parent thread is the point of entry of the request and exists even before engine parses a query. The main responsibilities of the parent thread are:

- Coordinate a parallel scan.
- Start parallel child workers.
- Collect rows from parallel threads and send to the client.
- Perform local and global aggregations.

> **Note**
> If a query plan has serial and parallel branches, one of the parallel tasks will be responsible for executing the serial branch.

The number of worker threads spawned for each task depends on:

- Whether the request was eligible for parallelism as determined by the Query Optimizer.

- What the actual available [degree of parallelism (DOP)](<../../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/_index.md>) in the system is, based on current load. This may differ from estimated DOP, which is based on the server configuration for max degree of parallelism (MAXDOP). For example, the server configuration for MAXDOP may be 8 but the available DOP at runtime can be only 2, which affects query performance. Memory pressure and lack of workers are two conditions which reduce available DOP at runtime.

> **Note**
> The **max degree of parallelism (MAXDOP)** limit is set per task, not per request. This means that during a parallel query execution, a single request can spawn multiple tasks up to the MAXDOP limit, and each task will use one worker. For more information about MAXDOP, see [Configure the max degree of parallelism Server Configuration Option](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-degree-of-parallelism-server-configuration-option).
