---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/resource_governor_resource_pool/01_Resource_pool_concepts"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-resource-pool"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Resource governor resource pool - Resource pool concepts

[← overview](<_index.md>) · [Resource allocation among resource pools →](<02_Resource_allocation_among_resource.md>) · section 1/3 of [Resource governor resource pool](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Resource governor limits the amount of CPU, physical IO, and memory that application requests can use within the resource pool.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-resource-pool](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-resource-pool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A resource pool represents the physical resources of the server such as CPU, memory, and I/O. Depending on configuration, resources in a resource pool can be reserved or shared with other pools. The pool configuration is defined by specifying one or more of the following settings for each type of resource (CPU, memory, and physical I/O):

### MIN_CPU_PERCENT and MAX_CPU_PERCENT

These settings define the minimum and maximum guaranteed average CPU bandwidth for all requests in the resource pool when there is CPU contention. `MIN_CPU_PERCENT` is a reservation of CPU bandwidth for the resource pool that can't be used by other pools when contention is present. `MAX_CPU_PERCENT` is a soft limit for CPU bandwidth in the pool. The limit is enforced only if there is CPU contention with other pools.

For example, assume the Sales and Marketing departments in a company share the same SQL Server instance. The Sales department has a CPU-intensive workload with high-priority queries. The Marketing department also has a CPU-intensive workload, but has lower priority queries. By creating a separate resource pool for each department, you can assign a *minimum* CPU percentage of 40 for the Sales resource pool and a *maximum* CPU percentage of 30 for the Marketing resource pool. This configuration ensures that the Sales workload receives the CPU resources it requires and the Marketing workload doesn't affect the CPU demands of the Sales workload.

The maximum CPU percentage is an opportunistic maximum. If there is available CPU capacity, the requests use all of it, up to 100 percent. The maximum value only applies when there is contention for CPU resources. In the previous example, if the Sales workload isn't running, the Marketing workload can use 100 percent of the CPU if needed.

### CAP_CPU_PERCENT

The `CAP_CPU_PERCENT` setting is a hard limit on the CPU bandwidth for all requests in the resource pool. Workloads associated with the pool can use CPU capacity above the value of `MAX_CPU_PERCENT` if it's available, but not above the value of `CAP_CPU_PERCENT`. Based on the example in the previous section, let's assume that the Marketing department is being charged for their resource usage. They want predictable billing and don't want to pay for more than 30 percent of the CPU. This goal can be accomplished by setting `CAP_CPU_PERCENT` to 30 for the Marketing resource pool.

### MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT

These settings are the minimum and maximum amount of memory reserved for the resource pool that can't be shared with other resource pools.

Setting a minimum memory value for a pool reserves the memory for requests that execute in this resource pool. This setting is different from `MIN_CPU_PERCENT`, because the reserved memory might remain in the pool even when there are no requests in the workload groups belonging to this pool. Be careful when using this setting as this memory is unavailable for use by any other pool, even when there are no active requests. Setting a maximum memory value for a pool means that when requests are running in this pool, they never get more than this percentage of the overall memory.

For databases without [memory-optimized tables](<../../../01_Architecture_and_Storage/In-Memory_OLTP/introduction_to_memory_optimized_tables/_index.md>), the memory governed by `MIN_MEMORY_PERCENT` and `MAX_MEMORY_PERCENT` is specifically the query workspace memory, or query execution grant memory. The buffer pool memory (data and index pages) is always shared among all resource pools and isn't reserved or limited by resource governor. For more information on query execution memory grants, see [Memory grant considerations](<../../../01_Architecture_and_Storage/Engine_Architecture/memory_management_architecture_guide/06_Effects_of_min_memory_per_query.md#memory-grant-considerations>). For more information about using resource pools with memory-optimized tables, see [Bind a Database with Memory-Optimized Tables to a Resource Pool](<../../../01_Architecture_and_Storage/In-Memory_OLTP/bind_a_database_with_memory_optimized_tables/_index.md>).

### AFFINITY

This setting lets you affinitize a resource pool to one or more schedulers or NUMA nodes for greater isolation of CPU resources. To use the Sales and Marketing scenario from previous sections, let's assume that the Sales department needs a more isolated environment and wants 100 percent of a logical CPU at all times. By using the `AFFINITY` option, the Sales and Marketing workloads can be scheduled on different logical CPUs. Assuming the `CAP_CPU_PERCENT` on the Marketing pool is specified, the Marketing workload continues to use a maximum of 30 percent of one CPU, while the Sales workload uses 100 percent of another CPU.

### MIN_IOPS_PER_VOLUME and MAX_IOPS_PER_VOLUME

These settings are the minimum and maximum physical IO operations per second (IOPS) per disk volume for a resource pool. You can use these settings to control the physical IOs issued by user requests in a given resource pool. For example, the Sales department generates several end-of-month reports in large batches. The queries in these batches can generate IOs that can saturate the disk volume and affect the performance of other higher priority workloads on the same SQL Server instance. To isolate this workload, the `MIN_IOPS_PER_VOLUME` is set to 500 and the `MAX_IOPS_PER_VOLUME` is set to 2,000 for the Sales department resource pool.

### System and user-defined resource pools

Resource governor has two built-in resource pools, the `internal` pool and the `default` pool. You can create additional user-defined pools.

### Internal pool

The `internal` pool governs the resources consumed by the Database Engine itself. This pool always contains only the `internal` group, and the pool can't be modified in any way. Resource consumption by the `internal` pool isn't restricted. Any workloads in the pool are considered critical for the Database Engine to function. Resource governor allows the `internal` pool to pressure other pools even if it means a violation of limits set for the other pools.

> **Note**
> The `internal` pool and `internal` group resource usage isn't subtracted from the overall resource usage. Percentages are calculated from the overall resources available.

### Default pool

Initially, the `default` pool only contains the `default` workload group. You can't create or drop the `default` pool, but you can modify it. The `default` pool can contain user-defined workload groups in addition to the `default` group. Beginning with SQL Server 2016 (13.x), in addition to the `default` resource pool for Database Engine operations, there is a `default` external resource pool specifically for external processes, such as executing R scripts.

> **Note**
> The `default` group can be modified, but can't be moved out of the `default` pool.

### External pool

Users can create an external pool to define resources for the external processes. For R Services, this pool specifically governs `rterm.exe`, `BxlServer.exe`, `python.exe`, and other processes spawned by them. For more information, see [CREATE EXTERNAL RESOURCE POOL](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-resource-pool-transact-sql).

### User-defined resource pools

You can create user-defined resource pools for specific workloads in your environment. Resource governor provides DDL statements for creating, modifying, and deleting resource pools. For more information, see [Create a resource pool](<../create_a_resource_pool.md>), [Delete a resource pool](<../delete_a_resource_pool.md>), and [Change resource pool settings](<../change_resource_pool_settings.md>).
