---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/reorganize_and_rebuild_indexes/10_Index_maintenance_strategy"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize index maintenance to improve query performance and reduce resource consumption - Index maintenance strategy

[← What to consider before performing index maintenance](<09_What_to_consider_before_performing.md>) · [Limitations →](<11_Limitations.md>) · section 10/13 of [Optimize index maintenance to improve query performance and reduce resource consumption](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/13)** - This article describes index maintenance concepts, and a recommended strategy to maintain indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Microsoft recommends that customers consider and adopt the following index maintenance strategy:

- Don't assume that index maintenance always noticeably improves your workload.
- Measure the specific impact of reorganizing or rebuilding indexes on query performance in your workload. Query Store is a good way to measure the "before maintenance" and "after maintenance" performance using the [A/B testing](<../../../04_Query_Processing/Query_Store/query_store_usage_scenarios/03_A_B_testing.md#ab-testing>) technique.
- If you observe that rebuilding indexes improves performance, try replacing it with updating statistics. This can result in a similar improvement. In that case, you might not need to rebuild indexes as frequently, or at all, and instead can perform periodic statistics updates. For some statistics, you might need to increase the sampling ratio using the `WITH SAMPLE ... PERCENT` or `WITH FULLSCAN` clauses (this isn't common).
- Monitor index fragmentation and page density over time to see if there's a correlation between these values trending up or down, and query performance. If higher fragmentation or lower page density degrade performance unacceptably, reorganize or rebuild indexes. It's often sufficient to only reorganize or rebuild specific indexes used by queries with degraded performance. This avoids a higher resource cost of maintaining every index in the database.
- Establishing a correlation between fragmentation/page density and performance also lets you determine the frequency of index maintenance. don't assume that maintenance must be performed on a fixed schedule. A better strategy is to monitor fragmentation and page density, and run index maintenance as needed before performance degrades unacceptably.
- If you determined that index maintenance is needed and its resource cost is acceptable, perform maintenance during low resource usage times, if possible.
- Test periodically, as resource usage patterns can change over time.

### Index maintenance in Azure SQL Database and Azure SQL Managed Instance

In addition to the above considerations and strategy, in Azure SQL Database and Azure SQL Managed Instance it's particularly important to consider the costs and benefits of index maintenance. Customers should perform it only when there's a demonstrated need, and taking into account the following points.

- Azure SQL Database and Azure SQL Managed Instance implement [resource governance](https://learn.microsoft.com/en-us/azure/azure-sql/database/resource-limits-logical-server#resource-governance) to set bounds on CPU, memory, and I/O consumption according to the provisioned pricing tier. These bounds apply to all user workloads, including index maintenance. If cumulative resource consumption by all workloads approaches resource bounds, the rebuild or reorganize operation can degrade performance of other workloads due to resource contention. For example, bulk data loads can become slower because transaction log I/O is at 100% due to a concurrent index rebuild. In Azure SQL Managed Instance, this impact can be reduced by running index maintenance in a separate [resource governor](<../../../08_Operations/Resource_Governor/resource_governor/_index.md>) workload group with restricted resource allocation, at the expense of extending index maintenance duration.
- For cost savings, customers often provision databases, elastic pools, and managed instances with minimal resource headroom. The pricing tier is chosen to be sufficient for application workloads. To accommodate a significant increase in resource usage due to index maintenance without degrading application performance, customers might have to provision more resources and increase costs, without necessarily improving application performance.
- In elastic pools, resources are shared across all databases in a pool. Even if a particular database is idle, performing index maintenance on that database can affect application workloads running concurrently in other databases in the same pool. For more information, see [Resource management in dense elastic pools](https://learn.microsoft.com/en-us/azure/azure-sql/database/elastic-pool-resource-management).
- For most types of storage used in Azure SQL Database and Azure SQL Managed Instance, there's no difference in performance between sequential I/O and random I/O. This reduces the impact of index fragmentation on query performance.
- When using either [Read scale-out](https://learn.microsoft.com/en-us/azure/azure-sql/database/read-scale-out) or [Geo-replication](https://learn.microsoft.com/en-us/azure/azure-sql/database/active-geo-replication-overview), data latency on replicas often increases while index maintenance is being performed on the primary replica. If a geo-replica is provisioned with insufficient resources to sustain an increase in transaction log generation caused by index maintenance, it can lag far behind the primary, causing the system to reseed it. That makes the replica unavailable until reseeding is complete. Additionally, in Premium and Business Critical service tiers, replicas used for high availability can similarly get far behind the primary during index maintenance. If a failover is required during or soon after index maintenance, it can take longer than expected.
- If an index rebuild runs on the primary replica, and a long-running query executes on a readable replica at the same time, the query can get automatically terminated to prevent blocking the redo thread on the replica.

There are specific but uncommon scenarios when one-time or periodic index maintenance might be needed in Azure SQL Database and Azure SQL Managed Instance:

- To increase page density and reduce used space in the database, and thus stay within the size limit of the pricing tier. This avoids having to scale up to a higher pricing tier with a higher size limit.
- If it becomes necessary to shrink files, consider rebuilding or reorganizing indexes before shrinking to increase page density. This makes the shrink operation faster because it needs to move fewer pages. For more information, visit:
  - [Manage file space for databases in Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/file-space-manage)
  - [Manage file space for databases in Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/file-space-manage)

> **Tip**
> If you determine that index maintenance is necessary for your Azure SQL Database and Azure SQL Managed Instance workloads, you should either reorganize indexes, or use online index rebuild. This lets query workloads access tables while indexes are being rebuilt.
>
> Additionally, making the operation resumable lets you avoid restarting it from the beginning if it gets interrupted by a planned or unplanned database failover. Using resumable index operations is particularly important when indexes are large.

> **Tip**
> Offline index operations typically complete faster than online operations. They should be used when tables aren't accessed by queries during the operation, for example after loading data into staging tables as part of a sequential ETL process.

<a id="Restrictions"></a>
