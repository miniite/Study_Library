---
id: "TOOLS/SQL_Server/04_Query_Processing/Parameter_Sensitivity/parameter_sensitive_plan_optimization/04_Known_issues"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Parameter_Sensitivity"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/parameter-sensitive-plan-optimization"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Parameter Sensitive Plan optimization - Known issues

[← Considerations](<03_Considerations.md>) · [Related content →](<05_Related_content.md>) · section 4/5 of [Parameter Sensitive Plan optimization](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about Parameter Sensitive Plan Optimization in the Query Store.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/parameter-sensitive-plan-optimization](https://learn.microsoft.com/en-us/sql/relational-databases/performance/parameter-sensitive-plan-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Issue | Date discovered | Status | Date resolved |
| --- | --- | --- | --- |
| Access Violation exception occurs in Query Store in SQL Server 2022 (16.x) under certain conditions. You might encounter Access violation exceptions when PSP optimization Query Store integration is enabled. For more information, see the update in [Parameter Sensitive Plan Optimization, Why?](https://techcommunity.microsoft.com/blog/sqlserver/parameter-sensitive-plan-optimization-why/3836281) | March 2023 | Resolved | August 2023 (SQL Server 2022 CU 7) |
| Access violation exception can occur on readable secondary replicas under certain conditions in SQL Server 2025 (17.x). You might encounter access violation exceptions when PSP optimization is enabled on a readable secondary database that has been configured to use the [Query Store for readable secondary replicas](<../../Query_Store/query_store_for_secondary_replicas/_index.md>) feature. | September 2025 | Resolved | January 2026 (SQL Server 2025 CU 1) |

### Resolved

#### Access violation exception can occur on readable secondary replicas under certain conditions

(Resolved in January 2026)

Queries that meet the following conditions could experience an access violation when a parameter sensitive plan (PSP) [query variant](#query-variant) can't determine the persisted state of its parent dispatcher statement:

- Executed on a secondary replica
- Sensitive to parameter sniffing
- Eligible for parameter sensitive plan (PSP) optimization

#### Access violation exception occurs in Query Store in SQL Server 2022 under certain conditions

(Resolved in March 2023)

> **Note**
> SQL Server 2022 (16.x) [Cumulative Update 7](https://learn.microsoft.com/en-us/troubleshoot/sql/releases/sqlserver-2022/cumulativeupdate7) released several fixes for a race condition that can lead to an access violation.

This issue occurred because of a race condition that can be caused when the runtime statistics for an executed query are being persisted from the in memory representation of the Query Store (found in the `MEMORYCLERK_QUERYDISKSTORE_HASHMAP` memory clerk) to the on disk version of the Query Store. The runtime statistics, shown as Runtime Stats, are kept in memory for a period of time, defined by the `DATA_FLUSH_INTERVAL_SECONDS` option of the `SET QUERY_STORE` statement (the default value is 15 minutes). You can use the Management Studio Query Store dialog box to enter a value for Data Flush Interval (Minutes), which is internally converted to seconds. If the system is under memory pressure, runtime statistics can be flushed to disk earlier than defined with the `DATA_FLUSH_INTERVAL_SECONDS` option. When additional Query Store background threads related to Query Store query plan cleanup (that is, `STALE_QUERY_THRESHOLD_DAYS` and/or `MAX_STORAGE_SIZE_MB` Query Store options), queries from the Query Store, there's a scenario in which a query variant and/or its associated dispatcher statement can become dereferenced prematurely. This can result in an access violation during insert or delete operations of query variants into the Query Store.

Refer to the [Remarks](<../../Query_Store/how_query_store_collects_data.md#remarks>) section of the How Query Store Collects Data article for more information around Query Store operations.
