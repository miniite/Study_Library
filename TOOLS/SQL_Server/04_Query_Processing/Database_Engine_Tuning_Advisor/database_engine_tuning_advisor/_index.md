---
id: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor/database_engine_tuning_advisor"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/database-engine-tuning-advisor"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Database Engine Tuning Advisor

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/database-engine-tuning-advisor)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Database Engine Tuning Advisor to troubleshoot, tune a large set of queries, analyze design changes, and manage storage space in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/database-engine-tuning-advisor](https://learn.microsoft.com/en-us/sql/relational-databases/performance/database-engine-tuning-advisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  The Microsoft Database Engine Tuning Advisor (DTA) analyzes databases and makes recommendations that you can use to optimize query performance. You can use the Database Engine Tuning Advisor to select and create an optimal set of indexes, indexed views, or table partitions without having an expert understanding of the database structure or the internals of SQL Server. Using the DTA, you can perform the following tasks:
  
-   Troubleshoot the performance of a specific problem query  
  
-   Tune a large set of queries across one or more databases  
  
-   Perform an exploratory what-if analysis of potential physical design changes  
  
-   Manage storage space  
  
  
> **Note**
> The Database Engine Tuning Advisor is not supported for Azure SQL Database or Azure SQL Managed Instance. Instead, consider the strategies recommended in [Monitoring and performance tuning in Azure SQL Database and Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/database/monitor-tune-overview). For Azure SQL Database, see also the [Database Advisor performance recommendations for Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/database-advisor-implement-performance-recommendations).

## Sections (read in order)

1. [Database Engine Tuning Advisor benefits](<01_Database_Engine_Tuning_Advisor_ben.md>)
2. [DTA Components and Concepts](<02_DTA_Components_and_Concepts.md>)
3. [Limitations and Restrictions](<03_Limitations_and_Restrictions.md>)
4. [Dependency on xp_msver extended stored procedure](<04_Dependency_on_xp_msver_extended_st.md>)
5. [Database Engine Tuning Advisor tasks](<05_Database_Engine_Tuning_Advisor_tas.md>)
