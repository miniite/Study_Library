---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_what_s_new/01_Feature_summary_for_product_releas"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What's new in columnstore indexes - Feature summary for product releases

[← overview](<_index.md>) · [SQL Server 2025 (17.x) →](<02_SQL_Server_2025_17_x.md>) · section 1/7 of [What's new in columnstore indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - This article explains features by version and the latest new features of SQL Server columnstore indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This table summarizes key features for columnstore indexes and the products in which they are available.

For feature availability in Azure SQL Managed Instance with a SQL Server [update policy](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy), refer to the column for the corresponding version of SQL Server.

| Columnstore Index Feature | SQL Server 2016 (13.x)<sup>1</sup> | SQL Server 2017 (14.x) | SQL Server 2019 (15.x) | SQL Server 2022 (16.x) | SQL Server 2025 (17.x) | Azure SQL Database<sup>2</sup> and Azure SQL Managed Instance<sup>[AUTD](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy#always-up-to-date-update-policy)</sup> | Azure Synapse Analytics and Warehouse in Microsoft Fabric |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Batch mode execution for multi-threaded queries<sup>3</sup> | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Batch mode execution for single-threaded queries | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Archival compression option | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Snapshot isolation and read-committed snapshot isolation | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Specify columnstore index when creating a table | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Always On supports columnstore indexes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Always On readable secondary supports read-only nonclustered columnstore index | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Always On readable secondary supports updateable columnstore indexes | Yes | Yes | Yes | Yes | Yes | No | No |
| Read-only nonclustered columnstore index on heap or B-tree | Yes<sup>4</sup> | Yes<sup>4</sup> | Yes<sup>4</sup> | Yes<sup>4</sup> | Yes<sup>4</sup> | Yes<sup>4</sup> | Yes<sup>4</sup> |
| Updateable nonclustered columnstore index on heap or B-tree | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Additional B-tree indexes allowed on a heap or B-tree that has a nonclustered columnstore index | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Updateable clustered columnstore index | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| B-tree index on a clustered columnstore index | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Columnstore index on a memory-optimized table | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Nonclustered columnstore index definition supports using a filtered condition | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Compression delay option for columnstore indexes in `CREATE TABLE` and `ALTER TABLE` | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Support for nvarchar(max) type | No | Yes | Yes | Yes | Yes | Yes | No<sup>5</sup> |
| Columnstore index can have a non-persisted computed column | No | Yes | Yes | Yes | Yes | No | No |
| Tuple mover background merge support | No | No | Yes | Yes | Yes | Yes | Yes |
| Ordered clustered columnstore indexes | No | No | No | Yes | Yes | Yes | Yes |
| Ordered non-clustered columnstore indexes | No | No | No | No | Yes | Yes | No |
| Online columnstore index create and rebuild | No | No | No | Yes | Yes | Yes | No |
| Online ordered columnstore index create and rebuild | No | No | No | No | Yes | Yes | No |

<sup>1</sup> For SQL Server 2016 (13.x) SP1 and later versions, columnstore indexes are available in all editions. For SQL Server 2016 (13.x) (before SP1) and earlier versions, columnstore indexes are only available in the Enterprise Edition.
<sup>2</sup> For Azure SQL Database, columnstore indexes are available in the DTU Premium tiers, DTU Standard tiers - S3 and above, and all vCore tiers.
<sup>3</sup> The degree of parallelism (DOP) for [batch mode](<../../../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/01_Execution_modes.md#batch-mode-execution>) operations is limited to 2 for SQL Server Standard Edition and 1 for SQL Server Web and Express Editions. This limitation refers to columnstore indexes created over disk-based tables and memory-optimized tables.
<sup>4</sup> To create a read-only nonclustered columnstore index, store the index on a read-only filegroup.
<sup>5</sup> Not supported in dedicated SQL pools but is supported in serverless SQL pool.
