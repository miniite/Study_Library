---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/resource_governor/02_Interoperability_and_limitations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Resource governor - Interoperability and limitations

[← Benefits of resource governor](<01_Benefits_of_resource_governor.md>) · [Resource concepts →](<03_Resource_concepts.md>) · section 2/4 of [Resource governor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn about the SQL Server resource governor feature that limits the amount of CPU, physical I/O, and memory that query workloads can use.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Resource governor can be used with Always On [availability groups](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/overview-of-always-on-availability-groups-sql-server) and [failover cluster instances](https://learn.microsoft.com/en-us/sql/sql-server/failover-clusters/windows/always-on-failover-cluster-instances-sql-server). The following considerations apply:
  - When used in SQL Server, resource governor must be configured on each SQL Server instance that hosts an availability group. Resource governor configuration doesn't propagate from the primary availability group replica to secondary replicas. We recommend that you use the same resource governor configuration for all SQL Server Database Engine instances hosting availability replicas. This ensures consistent behavior as availability group failovers occur.
  - When used in Azure SQL Managed Instance, resource governor configuration propagates from the primary replica to all secondary replicas because the `master` database of the primary replica is replicated to all secondary replicas. This includes high availability and geo-replication secondaries. For more information, see [Resource governor](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/transact-sql-tsql-differences-sql-server#resource-governor).
  - If you use contained availability groups, see [Interactions with other features](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/contained-availability-groups-overview#resource-governor) for more information.
- Resource management is limited to the SQL Server Database Engine. Resource governor can't be used for Analysis Services, Integration Services, and Reporting Services.
- Resource governor doesn't provide workload monitoring or workload management across multiple SQL Server instances.
- Very short queries, such as queries in some OLTP workloads, might not use CPU long enough to apply CPU bandwidth controls. This might skew CPU usage statistics and limit the effectiveness of CPU resource governance.
- The ability to govern physical I/O applies only to user operations and not system tasks. System tasks perform transaction log, checkpoint, and lazy writer I/O. Resource governor governs user physical reads I/O but not write I/O performed by system tasks.
- You can't modify resource governance controls for the `internal` resource pool and workload group.
