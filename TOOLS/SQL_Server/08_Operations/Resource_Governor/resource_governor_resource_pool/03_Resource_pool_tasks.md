---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/resource_governor_resource_pool/03_Resource_pool_tasks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-resource-pool"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Resource governor resource pool - Resource pool tasks

[← Resource allocation among resource pools](<02_Resource_allocation_among_resource.md>) · [overview ↑](<_index.md>) · section 3/3 of [Resource governor resource pool](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Resource governor limits the amount of CPU, physical IO, and memory that application requests can use within the resource pool.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-resource-pool](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-resource-pool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Resource pools can govern a variety of system resources. For more information, see [CREATE RESOURCE POOL](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-resource-pool-transact-sql).

For more samples and a complete walkthrough, see [Tutorial: Resource governor configuration examples and best practices](<../resource_governor_walkthrough/_index.md>).

| Task description | Article |
|:--|:--|
| Create a resource pool | [Create a resource pool](<../create_a_resource_pool.md>) |
| Modify resource pool settings | [Change resource pool settings](<../change_resource_pool_settings.md>) |
| Delete a resource pool | [Delete a resource pool](<../delete_a_resource_pool.md>) |

Resource governor provides DDL statements for creating, modifying, and deleting resource pools.

For more information, including the details about resource pool reservations and limits, see:

- [CREATE RESOURCE POOL](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-resource-pool-transact-sql)
- [ALTER RESOURCE POOL](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-pool-transact-sql)
- [DROP RESOURCE POOL](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-resource-pool-transact-sql)

## Related content

- [Resource governor](<../resource_governor/_index.md>)
- [Resource governor workload group](<../resource_governor_workload_group.md>)
- [Resource governor classifier function](<../resource_governor_classifier_function/_index.md>)
- [Configure resource governor using a template](<../configure_resource_governor_using_a_template.md>)
- [View and modify resource governor properties](<../view_resource_governor_properties.md>)
