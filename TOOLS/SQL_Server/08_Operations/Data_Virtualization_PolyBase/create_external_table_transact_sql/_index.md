---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE (Transact-SQL)

**Learn page, split into 33 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - CREATE EXTERNAL TABLE (Transact-SQL) creates an external table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2016 (13.x) and later versions ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Creates an external table.

This article provides the syntax, arguments, remarks, permissions, and examples for whichever SQL product you choose.

## Sections (read in order)

1. [Select a product](<01_Select_a_product.md>)
2. [Overview: SQL Server](<02_Overview_SQL_Server.md>)
3. [Arguments](<03_Arguments.md>)
4. [Permissions](<04_Permissions.md>)
5. [Remarks](<05_Remarks.md>)
6. [Limitations](<06_Limitations.md>)
7. [Examples](<07_Examples.md>)
8. [Related content](<08_Related_content.md>)
9. [Syntax](<09_Syntax.md>)
10. [Arguments](<10_Arguments.md>)
11. [Permissions](<11_Permissions.md>)
12. [Remarks](<12_Remarks.md>)
13. [Limitations](<13_Limitations.md>)
14. [Examples](<14_Examples.md>)
15. [Related content](<15_Related_content.md>)
16. [Overview: Azure Synapse Analytics](<16_Overview_Azure_Synapse_Analytics.md>)
17. [Syntax](<17_Syntax.md>)
18. [Arguments](<18_Arguments.md>)
19. [Permissions](<19_Permissions.md>)
20. [Remarks](<20_Remarks.md>)
21. [Limitations](<21_Limitations.md>)
22. [Examples](<22_Examples.md>)
23. [Related content](<23_Related_content.md>)
24. [Arguments](<24_Arguments.md>)
25. [Permissions](<25_Permissions.md>)
26. [Limitations](<26_Limitations.md>)
27. [Examples](<27_Examples.md>)
28. [Overview: Microsoft Fabric](<28_Overview_Microsoft_Fabric.md>)
29. [Arguments](<29_Arguments.md>)
30. [Permissions](<30_Permissions.md>)
31. [Remarks](<31_Remarks.md>)
32. [Limitations](<32_Limitations.md>)
33. [Examples](<33_Examples.md>)
