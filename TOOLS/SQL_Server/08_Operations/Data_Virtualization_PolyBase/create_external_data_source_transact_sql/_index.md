---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_data_source_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL DATA SOURCE (Transact-SQL)

**Learn page, split into 45 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - CREATE EXTERNAL DATA SOURCE creates an external data source used to establish connectivity and data virtualization from SQL Server and Azure SQL platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2016 (13.x) and later versions ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Creates an external data source for querying external data, used for PolyBase and data virtualization features.

This article provides the syntax, arguments, remarks, permissions, and examples for whichever SQL product you choose.

## Sections (read in order)

1. [Select a product](<01_Select_a_product.md>)
2. [Overview: SQL Server 2017](<02_Overview_SQL_Server_2017.md>)
3. [Arguments](<03_Arguments.md>)
4. [Permissions](<04_Permissions.md>)
5. [Examples](<05_Examples.md>)
6. [Examples: Bulk operations](<06_Examples_Bulk_operations.md>)
7. [Related content](<07_Related_content.md>)
8. [Overview: SQL Server 2019](<08_Overview_SQL_Server_2019.md>)
9. [Arguments](<09_Arguments.md>)
10. [Permissions](<10_Permissions.md>)
11. [Security](<11_Security.md>)
12. [Examples](<12_Examples.md>)
13. [Examples: Bulk operations](<13_Examples_Bulk_operations.md>)
14. [Related content](<14_Related_content.md>)
15. [Overview: SQL Server 2022](<15_Overview_SQL_Server_2022.md>)
16. [Arguments](<16_Arguments.md>)
17. [Permissions](<17_Permissions.md>)
18. [Examples](<18_Examples.md>)
19. [Examples: Bulk Operations](<19_Examples_Bulk_Operations.md>)
20. [Related content](<20_Related_content.md>)
21. [Overview: SQL Server 2025](<21_Overview_SQL_Server_2025.md>)
22. [Arguments](<22_Arguments.md>)
23. [Permissions](<23_Permissions.md>)
24. [Examples](<24_Examples.md>)
25. [Examples: Bulk Operations](<25_Examples_Bulk_Operations.md>)
26. [Related content](<26_Related_content.md>)
27. [Overview: Azure SQL Database](<27_Overview_Azure_SQL_Database.md>)
28. [Arguments](<28_Arguments.md>)
29. [Examples](<29_Examples.md>)
30. [Examples: Bulk operations](<30_Examples_Bulk_operations.md>)
31. [Examples: Azure SQL Edge](<31_Examples_Azure_SQL_Edge.md>)
32. [Related content](<32_Related_content.md>)
33. [Overview: Azure Synapse Analytics](<33_Overview_Azure_Synapse_Analytics.md>)
34. [Arguments](<34_Arguments.md>)
35. [Security](<35_Security.md>)
36. [Examples](<36_Examples.md>)
37. [Related content](<37_Related_content.md>)
38. [Overview: Azure SQL Managed Instance](<38_Overview_Azure_SQL_Managed_Instanc.md>)
39. [Arguments](<39_Arguments.md>)
40. [Examples](<40_Examples.md>)
41. [Related content](<41_Related_content.md>)
42. [Arguments](<42_Arguments.md>)
43. [Examples](<43_Examples.md>)
44. [Related content](<44_Related_content.md>)
45. [Examples](<45_Examples.md>)
