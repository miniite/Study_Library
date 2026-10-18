---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_for_secondary_replicas/01_Availability"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store for readable secondary replicas (preview) - Availability

[← overview](<_index.md>) · [Supported high availability scenarios →](<02_Supported_high_availability_scenar.md>) · section 1/7 of [Query Store for readable secondary replicas (preview)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Query Store can be configured to monitor and tuning workloads on secondary read-only replicas.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Query Store for readable secondary replicas is available starting in SQL Server 2025 (17.x), as well as Azure SQL Database. It's also available in Azure SQL Managed Instance with the [Always-up-to-date update policy](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy#always-up-to-date-update-policy) and the [SQL Server 2025 update policy](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy#sql-server-2025-update-policy). For SQL Server 2022 (16.x), Query Store for readable secondary replicas requires enabling trace flag 12606 to use the feature.

The following table summarizes the availability and the enabled state of Query store for readable secondaries.

| Platform | Available | Enabled by default |
| --- | --- | --- |
| Azure SQL Database | Yes<sup>1</sup> | Yes (always enabled) |
| SQL database in Microsoft Fabric | Yes | Yes (always enabled) |
| Azure SQL Managed Instance<sup>[AUTD](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy?view=azuresql-mi&preserve-view=true#always-up-to-date-update-policy)</sup> | Yes | Yes (always enabled) |
| Azure SQL Managed Instance<sup>[2025](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy?view=azuresql-mi&preserve-view=true#sql-server-2025-update-policy)</sup> | Yes | No (can be enabled, per database) |
| Azure SQL Managed Instance<sup>[2022](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy?view=azuresql-mi&preserve-view=true#sql-server-2022-update-policy)</sup> | No | No |
| SQL Server 2025 (17.x) | Yes | No (can be enabled, per database) |
| SQL Server 2022 (16.x) | No<sup>2</sup> | No |

<sup>1</sup> Query store for readable secondaries is not currently available in the Hyperscale service tier of Azure SQL Database.   
<sup>2</sup> Query Store for readable secondaries remains in **limited** preview for SQL Server 2022 (16.x), and is therefore **not** supported in production, and is disabled by default. To enable Query Store for readable secondaries in SQL Server 2022 (16.x) only, a trace flag 12606 is required to be enabled to the primary and all readable secondary replicas. Trace flag 12606 **is not** intended for production deployments that are based on SQL Server 2022 (16.x). For more information, see [SQL Server 2022 release notes](https://learn.microsoft.com/en-us/sql/sql-server/sql-server-2022-release-notes).
