---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_for_secondary_replicas/05_Query_Store_for_readable_secondary"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store for readable secondary replicas (preview) - Query Store for readable secondary replicas telemetry in Azure SQL Database

[← Remarks](<04_Remarks.md>) · [Performance considerations for Query Store for readable secondary replicas →](<06_Performance_considerations_for_Que.md>) · section 5/7 of [Query Store for readable secondary replicas (preview)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Query Store can be configured to monitor and tuning workloads on secondary read-only replicas.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to**: Azure SQL Database

When streaming Query Store [runtime statistics](https://learn.microsoft.com/en-us/azure/azure-sql/database/metrics-diagnostic-telemetry-logging-streaming-export-configure#query-store-runtime-statistics) through Azure diagnostic settings, two columns are included to help identify the replica source of the telemetry data:

- `is_primary_b`: A Boolean value indicating whether the data originated from the primary replica (true) or a secondary replica (false)
- `replica_group_id`: An integer that corresponds to the replica role

These columns are essential for disambiguating metrics and performance data when analyzing workloads across replica sets. When configuring diagnostic settings to stream Query Store runtime statistics to Log Analytics, Event Hubs, or Azure Storage, ensure your queries and dashboards account for these columns to properly segment data by replica role. For more information on configuring diagnostic settings and available metrics, see [Diagnostic settings in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/platform/diagnostic-settings).

> **Important**
> The [Query Performance Insight for Azure SQL Database (QPI)](https://learn.microsoft.com/en-us/azure/azure-sql/database/query-performance-insight-use) `does not` currently support the `replica_group_id` concept. Data displayed within the dashboard will aggregate all runtime and wait statistics data from all replica.

<a id="performance-considerations-for-query-store-for-readable-secondaries"></a>
