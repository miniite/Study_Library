---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_for_secondary_replicas"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store for readable secondary replicas (preview)

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas)

<!-- explainer:start -->
> **From Microsoft Learn** - Query Store can be configured to monitor and tuning workloads on secondary read-only replicas.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2022 (16.x) and later versions ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Query Store for readable secondary replicas enables Query Store insights for workloads that run on secondary replicas. When enabled, secondary replicas stream query execution information (such as runtime and wait statistics) to the primary replica, where the data is persisted in Query Store and made visible across all replicas.

> **Note**
> Query store for readable secondary replicas is currently in preview in all SQL Database Engine platforms. 

<a id="platform-support"></a>

## Sections (read in order)

1. [Availability](<01_Availability.md>)
2. [Supported high availability scenarios](<02_Supported_high_availability_scenar.md>)
3. [Enable Query Store for readable secondary replicas](<03_Enable_Query_Store_for_readable_se.md>)
4. [Remarks](<04_Remarks.md>)
5. [Query Store for readable secondary replicas telemetry in Azure SQL Database](<05_Query_Store_for_readable_secondary.md>)
6. [Performance considerations for Query Store for readable secondary replicas](<06_Performance_considerations_for_Que.md>)
7. [Related content](<07_Related_content.md>)
