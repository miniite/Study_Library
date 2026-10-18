---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_for_secondary_replicas/02_Supported_high_availability_scenar"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store for readable secondary replicas (preview) - Supported high availability scenarios

[← Availability](<01_Availability.md>) · [Enable Query Store for readable secondary replicas →](<03_Enable_Query_Store_for_readable_se.md>) · section 2/7 of [Query Store for readable secondary replicas (preview)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Query Store can be configured to monitor and tuning workloads on secondary read-only replicas.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Before you use Query Store for readable secondary replicas on a SQL Server 2025 (17.x) instance, an [Always On availability group](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/overview-of-always-on-availability-groups-sql-server) must be configured.

- For Azure SQL Database, Query Store for readable secondary replicas supports the following service tiers:
    - General purpose with [active geo-replication](https://learn.microsoft.com/en-us/azure/azure-sql/database/active-geo-replication-overview) or a [failover group](https://learn.microsoft.com/en-us/azure//azure-sql/database/failover-group-sql-db) configuration (no built-in high availability replicas; requires geo-replication or failover group configuration for secondary support)
    - Premium (includes built-in high availability replicas; active geo-replication or failover groups also supported)
    - Business critical (includes built-in high availability replicas; active geo-replication or failover groups also supported)
      
- For Azure SQL Managed Instance, Query Store for readable secondary replicas supports the following service tiers:
    - General purpose with a [failover group](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/failover-group-sql-mi) (no built-in high availability replicas; requires a failover group configuration for secondary support)
    - Business critical (includes built-in high availability replicas)

<a id="enable-query-store-for-readable-secondaries"></a>
