---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_overview/04_Ordered_columnstore_indexes"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Columnstore indexes: overview - Ordered columnstore indexes

[← When should I use a columnstore index?](<03_When_should_I_use_a_columnstore_in.md>) · [Metadata →](<05_Metadata.md>) · section 4/7 of [Columnstore indexes: overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - An overview on columnstore indexes. Columnstore indexes are the standard for storing and querying large data warehousing fact tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By enabling efficient segment elimination, ordered columnstore indexes provide faster performance by skipping large amounts of ordered data that don't match the query predicate. Loading data into an ordered columnstore index can take longer than in a non-ordered index because of the data sorting operation, however with ordered columnstore indexes queries can run faster afterwards.

- For more information on performance tuning data warehousing workloads in the SQL Database Engine with ordered columnstore indexes, see [Performance tuning with ordered columnstore indexes](<../ordered_columnstore_indexes/_index.md>).
- For more information on when to use which type of columnstore index, see [Choose the best columnstore index for your needs](<../columnstore_indexes_design_guidance/02_Choose_the_best_columnstore_index.md#choose-the-best-columnstore-index-for-your-needs>).

### Ordered columnstore index availability

Ordered columnstore indexes are available in the following platforms:

|Platform|Ordered *clustered* columnstore indexes|Ordered *nonclustered* columnstore indexes|
|:--|:--|:--|
|Azure SQL Database | Yes | Yes |
|Azure SQL Managed Instance<sup>AUTD</sup>|Yes|Yes|
|Azure SQL Managed Instance<sup>2025</sup>|Yes|Yes|
|Azure SQL Managed Instance<sup>2022</sup>|Yes|No|
|SQL database in Microsoft Fabric | Yes<sup>1</sup> | Yes |
|SQL Server 2025 (17.x)|Yes|Yes|
|SQL Server 2022 (16.x)|Yes|No|
|Dedicated SQL pool in Azure Synapse Analytics|[Yes](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql-data-warehouse/performance-tuning-ordered-cci)|No|

<sup>AUTD</sup> Applies to Azure SQL Managed Instance configured with the [Always-up-to-date update policy](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy#always-up-to-date-update-policy).   
<sup>2025</sup> Applies to Azure SQL Managed Instance configured with the [SQL Server 2025 update policy](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy#sql-server-2025-update-policy).   
<sup>2022</sup> Applies to Azure SQL Managed Instance configured with the [SQL Server 2022 update policy](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy#sql-server-2022-update-policy).   
<sup>1</sup>In Fabric SQL database, tables with clustered columnstore indexes are not [mirrored to Fabric OneLake](https://learn.microsoft.com/en-us/fabric/database/sql/mirroring-overview).
