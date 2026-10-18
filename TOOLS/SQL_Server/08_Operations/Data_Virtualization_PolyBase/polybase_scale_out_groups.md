---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_scale_out_groups"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-scale-out-groups"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PolyBase scale-out groups

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-scale-out-groups)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the PolyBase Group feature to create a cluster of SQL Server instances. This improves query performance for large data sets from external sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-scale-out-groups](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-scale-out-groups); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) SQL Server 2016 (13.x) and later versions on Windows

A standalone SQL Server instance with PolyBase can become a performance bottleneck when dealing with massive data sets in Hadoop or Azure Blob Storage. The PolyBase Group feature allows you to create a cluster of SQL Server instances to process large data sets from external data sources, such as Hadoop or Azure Blob Storage, in a scale-out fashion for better query performance. You can now scale your SQL Server compute to meet the performance demands of your workload. PolyBase Scale-out Groups, a group of SQL Server instances, enable you to process large external data sets in a parallel processing architecture. Data loading and query performance can increase linearly as you add more SQL Server instances to the group.

> **Important**
> The Microsoft SQL Server PolyBase scale-out groups has been retired. Scale-out group functionality was removed from the product in SQL Server 2022 (16.x) and later versions. PolyBase data virtualization will continue to be fully supported as a scale-up feature in SQL Server. For more information, see [Big data options on the Microsoft SQL Server platform](https://learn.microsoft.com/en-us/sql/big-data-cluster/big-data-options).

See [Data virtualization with PolyBase in SQL Server](<overview/_index.md>) and [Data virtualization with PolyBase in SQL Server](<overview/_index.md>).

![Diagram showing PolyBase scale-out groups.](<../../_media/polybase_scale_out_groups_525d18.png>)

## Head node

The head node contains the SQL Server instance to which PolyBase queries are submitted. Each PolyBase group can have only one head node. A head node is a logical group of SQL Server Database Engine, PolyBase Engine, and PolyBase Data Movement Service on the SQL Server instance. With SQL Server 2017 and SQL Server 2016, the head node must be an Enterprise Edition. Beginning with SQL Server 2019 the PolyBase head node can be either an Enterprise or Standard edition.

## Compute node

A compute node contains the SQL Server instance that assists with scale-out query processing on external data. A compute node is a logical group of SQL Server and the PolyBase data movement service on the SQL Server instance. A PolyBase group can have multiple compute nodes. The head node and the compute nodes must all run the same version of SQL Server. The initial release of SQL Server 2016 allowed the compute nodes to be either an Enterprise or Standard edition. Beginning with SQL Server 2016 SP1, all editions of SQL Server can be a compute node.

## Scale-out reads

When you query external SQL Server, Oracle, or Teradata instances, partitioned tables benefit from scale-out reads. Each node in a PolyBase scale-out group can spin up to eight readers to read external data. And each reader is assigned one partition to read in the external table.

For example, say you have an external SQL Server table with 12 monthly partitions and a three-node PolyBase scale-out group, each node uses four PolyBase readers to process each of the 12 partitions. This scenario is illustrated in the following image.

> **Note**
> This functionality is different to scale-out reads over Hadoop.

![Diagram of PolyBase scale-out reads.](<../../_media/polybase_scale_out_groups2_ea5c98.png>)

## Distributed query processing

PolyBase queries are submitted to the SQL Server on the head node. The part of the query that refers to external tables is handed-off to the PolyBase engine.

The PolyBase engine is the key component behind PolyBase queries. It parses the query on external data, generates the query plan, and distributes the work to the data movement service on the compute nodes for execution. After completion of the work, it receives the results from the compute nodes and submits them to SQL Server for processing and returning to the client.

The PolyBase data movement service receives instructions from the PolyBase engine and transfers data between HDFS and SQL Server, and between SQL Server instances on the head and compute nodes.

## Related content

- [sys.dm_exec_compute_nodes (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-compute-nodes-transact-sql)
- [sys.dm_exec_compute_node_status (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-compute-node-status-transact-sql)
- [sys.dm_exec_compute_node_errors (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-compute-node-errors-transact-sql)
- [Configure PolyBase scale-out groups on Windows](<configure_scale_out_groups_windows.md>)
