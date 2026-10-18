---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/resource_governor"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Resource governor

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the SQL Server resource governor feature that limits the amount of CPU, physical I/O, and memory that query workloads can use.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

You can use resource governor to manage Database Engine resource consumption and enforce policies for user workloads. Resource governor lets you reserve or limit the amount of CPU, memory, and physical I/O that user query workloads can use. You can also modify resource consumption behavior of each query, such as the degree of parallelism or the size of a memory grant.

Starting with SQL Server 2025 (17.x), you can:

- Use resource governor in the Enterprise, Enterprise Developer, Standard, and Standard Developer editions. In the previous versions, resource governor is only available in the Enterprise and Developer editions. For more information, see [What's new in SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/what-s-new-in-sql-server-2025).
- Use resource governor to enforce limits on the total amount of `tempdb` space consumed by an application or user workload. For more information, see [Tempdb space resource governance](<../tempdb_space_resource_governance/_index.md>).

For configuration and monitoring examples and to learn resource governor best practices, see [Tutorial: Resource governor configuration examples and best practices](<../resource_governor_walkthrough/_index.md>).

> **Note**
> While [Azure SQL Database leverages resource governor](https://azure.microsoft.com/blog/resource-governance-in-azure-sql-database/) (among other techniques) to manage resources, user configuration of resource pools and workload groups in Azure SQL Database isn't supported.
>
> Azure Synapse Analytics has a different implementation of a similar resource governance behavior via the [Workload classification feature](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql-data-warehouse/sql-data-warehouse-workload-classification).

## Sections (read in order)

1. [Benefits of resource governor](<01_Benefits_of_resource_governor.md>)
2. [Interoperability and limitations](<02_Interoperability_and_limitations.md>)
3. [Resource concepts](<03_Resource_concepts.md>)
4. [Resource governor tasks](<04_Resource_governor_tasks.md>)
