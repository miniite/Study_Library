---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/overview/02_Why_use_PolyBase"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/overview"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PolyBase overview - Why use PolyBase?

[← What is PolyBase?](<01_What_is_PolyBase.md>) · [Get started →](<03_Get_started.md>) · section 2/4 of [PolyBase overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Overview of PolyBase in SQL Server - supported connectors, version enhancements, installation steps, and upgrade guidance for data virtualization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/overview](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

PolyBase lets you join data from a SQL Server instance with external data. Before PolyBase allowed joining data to external data sources, you could either:

- Transfer half your data so that all the data was in one location.
- Query both sources of data, then write custom query logic to join and integrate the data at the client level.

PolyBase lets you use Transact-SQL to join the data.

PolyBase doesn't require you to install extra software to your Hadoop environment. You query external data by using the same T-SQL syntax used to query a database table. The support actions implemented by PolyBase all happen transparently. The query author doesn't need any knowledge about the external source.

### PolyBase uses

PolyBase enables the following scenarios in SQL Server:

- **Seamless data access:** Query other RDBMs or external files like CSV, Parquet, and Delta Lake tables using T-SQL as if they were native tables.
- **Off-loading cold data:** While keeping it easily accessible.
- **Enhanced productivity:** Reduce the time and effort required to integrate and analyze data from multiple sources.
- **Cost efficiency:** Minimize the need for data replication and storage costs associated with traditional data integration methods.
- **Real-time insights:** Enable real-time data querying and insights without delays caused by data movement or synchronization.
- **Security:** Use SQL Server security features for granular permissions, credential management, and control.

## Performance

There's no hard limit to the number of files or the amount of data that can be queried. Query performance depends on the amount of data, data format, the way data is organized, and complexity of queries and joins.

For more information on performance guidance and recommendations for PolyBase, see [Performance considerations in PolyBase for SQL Server](<../polybase_performance.md>).

<a id="upgrading-to-sql-server-2022"></a>

## Upgrade to SQL Server 2022

Starting in SQL Server 2022 (16.x) Hortonworks Data Platform (HDP) and Cloudera Distributed Hadoop (CDH) are no longer supported. Due to these changes, you must manually drop PolyBase external data sources created on previous versions of SQL Server that use `TYPE = HADOOP` or Azure Storage before migrating to SQL Server 2022 (16.x) or later. Dropping external data sources also requires dropping the associated database objects, such as database scoped credentials and external tables.

Azure Storage connectors must be changed based on the following reference table:

| External data source | From | To |
| --- | --- | --- |
| Azure Blob Storage | `wasb[s]` | `abs` |
| ADLS Gen 2 | `abfs[s]` | `adls` |
