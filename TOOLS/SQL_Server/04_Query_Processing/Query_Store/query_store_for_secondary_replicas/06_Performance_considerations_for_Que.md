---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_for_secondary_replicas/06_Performance_considerations_for_Que"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store for readable secondary replicas (preview) - Performance considerations for Query Store for readable secondary replicas

[← Query Store for readable secondary replicas telemetry in Azure SQL Database](<05_Query_Store_for_readable_secondary.md>) · [Related content →](<07_Related_content.md>) · section 6/7 of [Query Store for readable secondary replicas (preview)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Query Store can be configured to monitor and tuning workloads on secondary read-only replicas.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The channel used by secondary replicas to send query information back to the primary replica is the same channel used to keep secondary replicas up to date. What does `channel` mean here?

In an availability group (HADR) configuration, replicas synchronize with each other using a dedicated transport layer that carries log blocks, acknowledgments, and status messages between the primary and secondary replicas. This ensures data consistency and failover readiness.

When Query Store for readable secondary replicas is enabled, it doesn't create a separate network endpoint. Instead, it establishes a new logical communication path over the existing transport layer:

- For Azure SQL Database (non-Hyperscale), Azure SQL Managed Instance, and SQL Server, this uses the high availability and disaster recovery (HADR) Always On transport layer.

- For Azure SQL Database Hyperscale, a different transport layer called the Remote Blob I/O transport layer is used. The Remote Blob I/O transport layer is the communications channel between the compute nodes and the Log Service/Page Servers. The Remote Blob I/O transport layer provides a reliable, encrypted channel for moving log records and data pages.

This path multiplexes Query Store execution data (query text, plans, runtime/wait stats) alongside the normal log record traffic, using the same encrypted session. The feature has its own capture and receive queues, which can be viewed by querying the `sys.database_query_store_internal_state` view from any replica's perspective:

```sql
SELECT pending_message_count,
       messaging_memory_used_mb
FROM sys.database_query_store_internal_state;
```

Data from secondary replicas is persisted in the same Query Store tables on the primary, which can increase storage requirements. Under heavy load, you might observe latency or backpressure on the transport channel. The same ad hoc query capture limitations that apply to Query Store on the primary also apply to secondary replicas. For more information and guidance on managing Query Store size and capture policies, see [Keep the most relevant data in Query Store](<../best_practice_with_the_query_store/_index.md>).

### Negative query ID/plan ID visibility

Negative IDs indicate temporary in-memory placeholders for queries/plans on secondary replicas before persistence to the primary.

Before Query Store data is persisted to the primary from readable secondary replicas, queries and plans might be assigned temporary identifiers within the local in-memory representation of Query Store - the [MEMORYCLERK_QUERYDISKSTORE_HASHMAP](<../how_query_store_collects_data.md#remarks>). The query and plan IDs can appear as negative numbers and are placeholders until the primary replica assigns an authoritative identifier, which occurs after Query Store determines that a query meets the configured [capture mode requirements](<../manage_the_query_store/01_Set_the_optimal_Query_Store_Captur.md#set-the-optimal-query-store-capture-mode>). If a [custom capture policy](<../manage_the_query_store/02_Custom_capture_policies.md#custom-capture-policies>) is in place, you can review the requirements that must be met by querying the `sys.database_query_store_options` system catalog view.

```sql
SELECT query_capture_mode_desc,
       capture_policy_execution_count,
       capture_policy_total_compile_cpu_time_ms,
       capture_policy_total_execution_cpu_time_ms
FROM sys.database_query_store_options;
```

Once a query is designated as captured, its runtime/wait statistics and plan can be persisted, and the local temporary IDs are replaced with positive IDs. This also allows you to use plan forcing or hinting capabilities.
