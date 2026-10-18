---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/resource_governor_walkthrough"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-walkthrough"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Resource governor configuration examples and best practices

**Learn page, split into 6 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-walkthrough)

<!-- explainer:start -->
> **From Microsoft Learn** - Use examples to learn how to create and validate resource governor configuration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-walkthrough](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-walkthrough); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article contains walkthrough examples to help you configure resource governor and validate that your configuration works as expected. It starts with a simple example and progresses to the more complex ones.

The article also includes examples of resource governor [monitoring queries](#monitor-resource-governor-using-system-views) and a list of resource governor [best practices](#resource-governor-best-practices).

All examples assume that initially, resource governor is disabled and uses default settings, and that no user-defined resource pools, workload groups, and classifier functions exist.

> **Note**
> To modify resource governor configuration in Azure SQL Managed Instance, you must be in the context of the `master` database on the primary replica.

## Sections (read in order)

1. [Modify the default group](<01_Modify_the_default_group.md>)
2. [Use a user-defined workload group](<02_Use_a_user_defined_workload_group.md>)
3. [Use multiple resource pools and workload groups](<03_Use_multiple_resource_pools_and_wo.md>)
4. [Monitor resource governor using system views](<04_Monitor_resource_governor_using_sy.md>)
5. [Resource governor best practices](<05_Resource_governor_best_practices.md>)
6. [Related content](<06_Related_content.md>)
