---
id: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Intelligent query processing in SQL databases

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing)

<!-- explainer:start -->
> **From Microsoft Learn** - Intelligent query processing features to improve query performance in SQL Server, Azure SQL Managed Instance, and Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The intelligent query processing (IQP) feature family includes features with broad impact that improve the performance of existing workloads with minimal implementation effort to adopt. The following graphic details the family of IQP features and when they were first introduced for SQL Server. All IQP features are available in Azure SQL Managed Instance and Azure SQL Database. Some features depend on the database's compatibility level.

![Diagram representing the features in the intelligent query processing family and when they were introduced in SQL Server.](<../../../_media/intelligent_query_processing_features_acaff0.png>)

Watch this video for an overview of intelligent query processing:

&nbsp;

> [!VIDEO https://learn-video.azurefd.net/vod/player?show=data-exposed&ep=how-sql-is-getting-smarter-intelligent-query-processing-2017-to-today-data-exposed]

For demos and sample code of intelligent query processing (IQP) features, see the [GitHub sample repository](https://aka.ms/IQPDemos).

You can make workloads automatically eligible for intelligent query processing by enabling the applicable database compatibility level for the database. You can set this using Transact-SQL. For example:

```sql
ALTER DATABASE [WideWorldImportersDW]
    SET COMPATIBILITY_LEVEL = 170;
```

The following table details all intelligent query processing features, along with any requirement they have for database compatibility level. For complete details on all IQP features, including release notes and more in-depth descriptions, see [Intelligent query processing features in detail](<../intelligent_query_processing_details/_index.md>).

<a id="sql2025"></a>

## Sections (read in order)

1. [IQP features for Azure SQL Database and SQL Server 2025](<01_IQP_features_for_Azure_SQL_Databas.md>)
2. [IQP features for Azure SQL Database and SQL Server 2022](<02_IQP_features_for_Azure_SQL_Databas.md>)
3. [IQP features for Azure SQL Managed Instance](<03_IQP_features_for_Azure_SQL_Managed.md>)
4. [IQP features for SQL Server 2019](<04_IQP_features_for_SQL_Server_2019.md>)
5. [IQP features for SQL Server 2017](<05_IQP_features_for_SQL_Server_2017.md>)
6. [Query Store requirement](<06_Query_Store_requirement.md>)
7. [Related content](<07_Related_content.md>)
