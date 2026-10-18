---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/resource_governor_workload_group"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-workload-group"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Resource governor workload group

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-workload-group)

<!-- explainer:start -->
> **From Microsoft Learn** - Resource governor uses a workload group as a container for requests that are subject to common policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-workload-group](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-workload-group); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

A resource governor workload group is a container for requests that are subject to common policies. A workload group supports aggregate monitoring of the sessions and requests, and defines request policies. Each workload group is in a [resource pool](<resource_governor_resource_pool/_index.md>), which represents a subset of the physical resources of a Database Engine instance.

When a session is started, it is classified into a specific workload group. Workload group policies govern the requests executing on a session. Requests use the resources from the underlying resource pool.

## Workload group concepts

A workload group serves as a container for sessions that are similar according to the classification criteria applied to each session. A workload group allows the aggregate monitoring of resource consumption and the use of common policies to all requests in the group. For example, you can limit the degree of parallelism or the maximum size of a memory grant for each query executing in a workload group.

Resource governor has two built-in workload groups: the `internal` group and the `default` group. You can't change the classification policies of the `internal` group, but you can monitor it.

Sessions are classified into the `default` group if:

- A [classifier function](<resource_governor_classifier_function/_index.md>) doesn't exist.
- There is an attempt to classify the session into a nonexistent group.
- There is a general classification failure.

## Workload group tasks

Resource pools can govern a variety of system resources. For more information, see [CREATE WORKLOAD GROUP](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-workload-group-transact-sql).

For more samples and a complete walkthrough, see [Tutorial: Resource governor configuration examples and best practices](<resource_governor_walkthrough/_index.md>).

| Task description | Article |
|:--|:--|
| Create a workload group | [Create a workload group](<create_a_workload_group.md>) |
| Change workload group settings | [Change workload group settings](<change_workload_group_settings.md>) |
| Delete a workload group | [Delete a workload group](<delete_a_workload_group.md>) |
| Move a workload group | [Move a workload group](<move_a_workload_group.md>) |

Resource governor provides DDL statements for creating, modifying, and deleting workload groups.

For more information, including the policies that can be specified for a workload group, see:

- [CREATE WORKLOAD GROUP](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-workload-group-transact-sql)
- [ALTER WORKLOAD GROUP](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-workload-group-transact-sql)
- [DROP WORKLOAD GROUP](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-workload-group-transact-sql)

## Related content

- [Resource governor](<resource_governor/_index.md>)
- [Enable resource governor](<enable_resource_governor.md>)
- [Resource governor resource pool](<resource_governor_resource_pool/_index.md>)
- [Resource governor classifier function](<resource_governor_classifier_function/_index.md>)
- [Configure resource governor using a template](<configure_resource_governor_using_a_template.md>)
- [View and modify resource governor properties](<view_resource_governor_properties.md>)
