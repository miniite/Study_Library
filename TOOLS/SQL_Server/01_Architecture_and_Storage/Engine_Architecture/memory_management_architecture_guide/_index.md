---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/memory_management_architecture_guide"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Memory management architecture guide

**Learn page, split into 10 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about memory management architecture in SQL Server, including changes to memory management in previous versions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

## Sections (read in order)

1. [Windows Virtual Memory Manager + SQL Server memory architecture](<01_Windows_Virtual_Memory_Manager_SQL.md>)
2. [Changes to memory management starting with SQL Server 2012](<02_Changes_to_memory_management_start.md>)
3. [Changes to memory_to_reserve starting with SQL Server 2012](<03_Changes_to_memory_to_reserve_start.md>)
4. [Dynamic memory management](<04_Dynamic_memory_management.md>)
5. [Effects of min and max server memory](<05_Effects_of_min_and_max_server_memo.md>)
6. [Effects of min memory per query](<06_Effects_of_min_memory_per_query.md>)
7. [Buffer management](<07_Buffer_management.md>)
8. [Understand non-uniform memory access](<08_Understand_non_uniform_memory_acce.md>)
9. [Dynamic partition of memory objects](<09_Dynamic_partition_of_memory_object.md>)
10. [Related content](<10_Related_content.md>)
