---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/manage_the_query_store/04_Data_Flush_Interval_minutes"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for managing the Query Store - Data Flush Interval (minutes)

[← Query Store maximum size](<03_Query_Store_maximum_size.md>) · [Modify Query Store defaults →](<05_Modify_Query_Store_defaults.md>) · section 4/7 of [Best practices for managing the Query Store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn best practices for managing the SQL Server Query Store, including version specific details, managing custom capture policies, and other performance features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Data Flush Interval defines the frequency before collected runtime statistics are persisted to disk. In SQL Server Management Studio, the value is in minutes, but in Transact-SQL it's expressed in seconds. The default is 15 minutes (900 seconds).

- Increasing the data flush interval can reduce overall Query Store storage I/O impact, but cause the storage I/O workload to be more *spiky*, with fewer but heavier impacts to disk utilization.  Consider using a higher value if your workload doesn't generate a large number of different queries and plans, or if you can withstand longer time to persist data before a database shutdown. 
- Decreasing the data flush interval decreases the amount of Query Store data that would be lost in the event of a shutdown, power loss, or failover. It can also smoothen the storage I/O impact from Query Store by writing to disk more often, but with less data.

> **Note**
> Using trace flag 7745 prevents Query Store data from being written to disk in case of a failover or shutdown command. For more information, see [Use Query Store in mission-critical servers](<../best_practice_with_the_query_store/_index.md>).
