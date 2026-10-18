---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/data_virtualization_guide"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect, query, and export data with PolyBase

**Learn page, split into 13 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide)

<!-- explainer:start -->
> **From Microsoft Learn** - Guide to PolyBase and data virtualization across SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. Describes feature availability, connection methods, how to choose between OPENROWSET, external tables, and BULK INSERT, type mapping, and quick start examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2016 (13.x) and later versions ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

*Data virtualization* lets you run Transact-SQL (T-SQL) queries over external data without loading it into your database. You define an external data source, optional file format, and external table, and then query the external table with `SELECT` like any other table.

This guide helps you:

> [!div class="checklist"]
> - Understand which PolyBase features your SQL platform and version support.
> - Choose between `OPENROWSET`, external tables, and `BULK INSERT` for querying or ingesting data.
> - Follow step-by-step links for common scenarios.
> - Review performance, troubleshooting, and best practices for production workloads.

## Sections (read in order)

1. [Platform support](<01_Platform_support.md>)
2. [Common use cases](<02_Common_use_cases.md>)
3. [Which features are available where?](<03_Which_features_are_available_where.md>)
4. [Query external data](<04_Query_external_data.md>)
5. [Choose your scenario](<05_Choose_your_scenario.md>)
6. [Quick start examples](<06_Quick_start_examples.md>)
7. [T-SQL building blocks for PolyBase](<07_T_SQL_building_blocks_for_PolyBase.md>)
8. [T-SQL building blocks for PolyBase - When do you need CREATE MASTER KEY?](<08_T_SQL_building_blocks_for_PolyBase.md>)
9. [T-SQL building blocks for PolyBase - Remote data access with OPENROWSET and external tables](<09_T_SQL_building_blocks_for_PolyBase.md>)
10. [T-SQL building blocks for PolyBase - When to use OPENROWSET vs. external tables](<10_T_SQL_building_blocks_for_PolyBase.md>)
11. [T-SQL building blocks for PolyBase - BULK INSERT vs. OPENROWSET(BULK): Which one should I use?](<11_T_SQL_building_blocks_for_PolyBase.md>)
12. [T-SQL building blocks for PolyBase - Useful metadata functions](<12_T_SQL_building_blocks_for_PolyBase.md>)
13. [Performance, troubleshooting, and best practices](<13_Performance_troubleshooting_and_be.md>)
