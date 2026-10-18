---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/memory_management_architecture_guide/06_Effects_of_min_memory_per_query"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Memory management architecture guide - Effects of min memory per query

[← Effects of min and max server memory](<05_Effects_of_min_and_max_server_memo.md>) · [Buffer management →](<07_Buffer_management.md>) · section 6/10 of [Memory management architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Learn about memory management architecture in SQL Server, including changes to memory management in previous versions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `min memory per query` configuration option establishes the minimum amount of memory (in kilobytes) that will be allocated for the execution of a query. This is also known as the minimum memory grant. All queries must wait until the minimum memory requested can be secured, before execution can start, or until the value specified in the query wait server configuration option is exceeded. The wait type that is accumulated in this scenario is `RESOURCE_SEMAPHORE`.

> **Important**
> Don't set the `min memory per query` server configuration option too high, especially on very busy systems, because doing so could lead to:
>
> - Increased competition for memory resources.
> - Decreased concurrency by increasing the amount of memory for every single query, even if the required memory at runtime is lower that this configuration.
>
> For recommendations on using this configuration, see [Server configuration: min memory per query](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-min-memory-per-query-server-configuration-option#recommendations).

### Memory grant considerations

For *row mode execution*, the initial memory grant can't be exceeded under any condition. If more memory than the initial grant is needed to execute *hash* or *sort* operations, then the operations spill to disk. A hash operation that spills is supported by a Workfile in `tempdb`, while a sort operation that spills is supported by a [Worktable](<../../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/_index.md>).

A spill that occurs during a Sort operation is known as a [Sort Warnings Event Class](https://learn.microsoft.com/en-us/sql/relational-databases/event-classes/sort-warnings-event-class). Sort warnings indicate that sort operations don't fit into memory. This doesn't include sort operations involving the creation of indexes, only sort operations within a query (such as an `ORDER BY` clause used in a `SELECT` statement).

A spill that occurs during a hash operation is known as a [Hash Warning Event Class](https://learn.microsoft.com/en-us/sql/relational-databases/event-classes/hash-warning-event-class). These occur when a hash recursion or cessation of hashing (hash bailout) has occurred during a hashing operation.

- Hash recursion occurs when the build input doesn't fit into available memory, resulting in the split of input into multiple partitions that are processed separately. If any of these partitions still don't fit into available memory, it's split into subpartitions, which are also processed separately. This splitting process continues until each partition fits into available memory or until the maximum recursion level is reached.
- Hash bailout occurs when a hashing operation reaches its maximum recursion level and shifts to an alternate plan to process the remaining partitioned data. These events can cause reduced performance in your server.

For *batch mode execution*, the initial memory grant can dynamically increase up to a certain internal threshold by default. This dynamic memory grant mechanism is designed to allow memory-resident execution of *hash* or *sort* operations running in batch mode. If these operations still don't fit into memory, then the operations spill to disk.

For more information on execution modes, see the [Query Processing Architecture Guide](<../../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/01_Execution_modes.md#execution-modes>).
