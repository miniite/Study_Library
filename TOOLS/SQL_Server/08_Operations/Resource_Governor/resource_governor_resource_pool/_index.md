---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/resource_governor_resource_pool"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-resource-pool"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Resource governor resource pool

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-resource-pool)

<!-- explainer:start -->
> **From Microsoft Learn** - Resource governor limits the amount of CPU, physical IO, and memory that application requests can use within the resource pool.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-resource-pool](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-resource-pool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

In resource governor, a resource pool represents a subset of the physical resources of a Database Engine instance. Resource governor lets you specify limits on the total amount of CPU, physical IO, and memory that application requests can use within the resource pool.

Each resource pool can contain one or more [workload groups](<../resource_governor_workload_group.md>). When a session is created, it is classified into a specific workload group. Workload group policies govern the requests executing on a session. Requests use the resources from the underlying resource pool.

## Sections (read in order)

1. [Resource pool concepts](<01_Resource_pool_concepts.md>)
2. [Resource allocation among resource pools](<02_Resource_allocation_among_resource.md>)
3. [Resource pool tasks](<03_Resource_pool_tasks.md>)
