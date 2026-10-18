---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/resource_governor_resource_pool/02_Resource_allocation_among_resource"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-resource-pool"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Resource governor resource pool - Resource allocation among resource pools

[← Resource pool concepts](<01_Resource_pool_concepts.md>) · [Resource pool tasks →](<03_Resource_pool_tasks.md>) · section 2/3 of [Resource governor resource pool](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Resource governor limits the amount of CPU, physical IO, and memory that application requests can use within the resource pool.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-resource-pool](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-resource-pool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you configure CPU and memory limits and reservations, the sum of `MIN` values across all pools can't exceed 100 percent of the server resources. `MAX` and `CAP` values can be set anywhere in the range between the `MIN` value and 100 percent inclusive.

If a pool has a resource reservation by specifying a nonzero `MIN` value, the effective `MAX` value of other pools might be reduced. The least of the configured `MAX` value of a pool, and the sum of the `MIN` values of other pools is subtracted from 100 percent.

The following tables illustrate this concept. In these tables, `LEAST(X, Y)` means the smaller value of `X` and `Y`. All numeric values are percentages.

The first table shows the settings for the `internal` pool, the `default` pool, and two user-defined pools.

| Pool name | `MIN` | `MAX` | `Effective MAX` | `Shared %` | Comment |
| :-- | --: | --: | --: | --: | :-- |
| `internal` | 0 | 100 | 100 | 0 | `Effective MAX` and `Shared %` aren't applicable to the `internal` pool. |
| `default` | 0 | 100 | 30 | 30 | `Effective MAX = LEAST(100, 100 - (20 + 50)) = 30`<br />`Shared % = Effective MAX - MIN = 30` |
| `Pool 1` | 20 | 100 | 50 | 30 | `Effective MAX = LEAST(100, 100 - 50) = 50`<br />`Shared % = Effective MAX - MIN = 30` |
| `Pool 2` | 50 | 70 | 70 | 20 | `Effective MAX = LEAST(70, 100 - 20) = 70`<br />`Shared % = Effective MAX - MIN = 20` |

Using the preceding table as an example, we can further illustrate the adjustments that take place when another resource pool is created. This pool is named `Pool 3` and has a `MIN` setting of 5.

| Pool name | `MIN` | `MAX` | `Effective MAX` | `Shared %` | Comment |
| :-- | --: | --: | --: | --: | :-- |
| `internal` | 0 | 100 | 100 | 0 | `Effective MAX` and `Shared %` aren't applicable to the `internal` pool. |
| `default` | 0 | 100 | 25 | 25 | `Effective MAX = LEAST(100, 100 - (20 + 50 + 5)) = 25`<br />`Shared % = Effective MAX - MIN = 25` |
| `Pool 1` | 20 | 100 | 45 | 25 | `Effective MAX = LEAST(100, 100 - (50 + 5))) = 45`<br />`Shared % = Effective MAX - MIN = 25` |
| `Pool 2` | 50 | 70 | 70 | 20 | `Effective MAX = LEAST(70, 100 - (20 + 5))) = 70`<br />`Shared % = Effective MAX - MIN = 20` |
| `Pool 3` | 5 | 100 | 30 | 25 | `Effective MAX = LEAST(100, 100 - (50 + 20))) = 30`<br />`Shared % = Effective MAX - MIN = 25` |

The shared part of the pool is where the available resources can go if resources are available. However, when resources are consumed they go to the specified pool and aren't shared. This behavior can improve resource utilization in cases where there are no requests in a given pool and the resources not reserved to the pool can be freed up for other pools.

Some edge cases of pool configuration are:

- All pools define minimums that in total represent 100 percent of the server resources. In this case, the effective maximums are equal to minimums. This is equivalent to dividing the server resources into nonoverlapping pieces regardless of how resources are consumed inside any given pool.
- All pools have zero minimums. All pools share and compete for available resources and their runtime sizes are based on resource consumption in each pool. Other factors such as workload group policies play a role in shaping pool sizes.
