---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/reorganize_and_rebuild_indexes"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize index maintenance to improve query performance and reduce resource consumption

**Learn page, split into 13 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes)

<!-- explainer:start -->
> **From Microsoft Learn** - This article describes index maintenance concepts, and a recommended strategy to maintain indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article helps you decide when and how to perform index maintenance. It covers concepts such as index fragmentation and page density, and their impact on query performance and resource consumption. It describes two index maintenance methods: [reorganizing an index](#reorganize-an-index) and [rebuilding an index](#rebuild-an-index). The article also suggests an index maintenance [strategy](#index-maintenance-strategy) that balances potential performance improvements against resource consumption required for maintenance.

> **Note**
> This article doesn't apply to a dedicated SQL pool in Azure Synapse Analytics. For information on index maintenance for a dedicated SQL pool in Azure Synapse Analytics, see [Indexing dedicated SQL pool tables in Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql-data-warehouse/sql-data-warehouse-tables-index).

## Sections (read in order)

1. [Concepts: index fragmentation and page density](<01_Concepts_index_fragmentation_and_p.md>)
2. [Index maintenance methods: reorganize and rebuild](<02_Index_maintenance_methods_reorgani.md>)
3. [Index maintenance methods: reorganize and rebuild - Reorganize an index](<03_Index_maintenance_methods_reorgani.md>)
4. [Index maintenance methods: reorganize and rebuild - Rebuild an index](<04_Index_maintenance_methods_reorgani.md>)
5. [Index maintenance methods: reorganize and rebuild - Automatic index and statistics management](<05_Index_maintenance_methods_reorgani.md>)
6. [Index maintenance methods: reorganize and rebuild - Considerations specific to rebuilding and reorganizing rowstore indexes](<06_Index_maintenance_methods_reorgani.md>)
7. [Index maintenance methods: reorganize and rebuild - Considerations specific to rebuilding a columnstore index](<07_Index_maintenance_methods_reorgani.md>)
8. [Index maintenance methods: reorganize and rebuild - Considerations specific to reorganizing a columnstore index](<08_Index_maintenance_methods_reorgani.md>)
9. [What to consider before performing index maintenance](<09_What_to_consider_before_performing.md>)
10. [Index maintenance strategy](<10_Index_maintenance_strategy.md>)
11. [Limitations](<11_Limitations.md>)
12. [Examples](<12_Examples.md>)
13. [Related content](<13_Related_content.md>)
