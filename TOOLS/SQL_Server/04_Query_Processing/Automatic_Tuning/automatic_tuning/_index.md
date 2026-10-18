---
id: "TOOLS/SQL_Server/04_Query_Processing/Automatic_Tuning/automatic_tuning"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Automatic_Tuning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/automatic-tuning/automatic-tuning"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic tuning

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/automatic-tuning/automatic-tuning)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about automatic tuning in SQL Server and Azure SQL Database
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/automatic-tuning/automatic-tuning](https://learn.microsoft.com/en-us/sql/relational-databases/automatic-tuning/automatic-tuning); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2017 (14.x) and later versions ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Automatic tuning is a database feature that provides insight into potential query performance problems, recommend solutions, and automatically fix identified problems.

Automatic tuning, introduced in SQL Server 2017 (14.x), notifies you whenever a potential performance issue is detected and lets you apply corrective actions, or lets the Database Engine automatically fix performance problems. Automatic tuning SQL Server identifies and fixes performance issues caused by **query execution plan choice regressions**. Automatic tuning in Azure SQL Database and SQL database in Microsoft Fabric also creates necessary indexes and drops unused indexes. For more information on query execution plans, see [Execution Plans](<../../Execution_Plans/execution_plans.md>).

The SQL Server Database Engine monitors the queries that are executed on the database and automatically improves performance of the workload. The Database Engine has a built-in intelligence mechanism that can automatically tune and improve performance of your queries by dynamically adapting the database to your workload. There are two automatic tuning features that are available:

- **Automatic plan correction** identifies problematic query execution plans, such as a [parameter sensitivity or parameter sniffing](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>) issues, and fixes query execution plan-related performance problems by forcing the last known good plan before the regression occurred. **Applies to**: SQL Server (Starting with SQL Server 2017 (14.x)), Azure SQL Database, and SQL database in Microsoft Fabric, and Azure SQL Managed Instance

- **Automatic index management** identifies indexes that should be added in your database, and indexes that should be removed. **Applies to**: Azure SQL Database and SQL database in Microsoft Fabric

> **Note**
> In this article, features and behaviors of Azure SQL Database also apply to SQL database in Microsoft Fabric.

## Sections (read in order)

1. [Why automatic tuning?](<01_Why_automatic_tuning.md>)
2. [Automatic plan correction](<02_Automatic_plan_correction.md>)
3. [Automatic index management](<03_Automatic_index_management.md>)
4. [Related content](<04_Related_content.md>)
