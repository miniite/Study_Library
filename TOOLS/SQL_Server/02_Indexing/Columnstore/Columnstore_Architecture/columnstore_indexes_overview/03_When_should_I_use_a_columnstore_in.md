---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_overview/03_When_should_I_use_a_columnstore_in"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Columnstore indexes: overview - When should I use a columnstore index?

[← Why should I use a columnstore index?](<02_Why_should_I_use_a_columnstore_ind.md>) · [Ordered columnstore indexes →](<04_Ordered_columnstore_indexes.md>) · section 3/7 of [Columnstore indexes: overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - An overview on columnstore indexes. Columnstore indexes are the standard for storing and querying large data warehousing fact tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Recommended use cases:

- Use a clustered columnstore index to store fact tables and large dimension tables for data warehousing workloads. This method improves query performance and data compression by up to 10 times. For more information, see [Columnstore indexes for data warehousing](<../columnstore_indexes_data_warehouse.md>).

- Use a nonclustered columnstore index to perform analysis in real time on an OLTP workload. For more information, see [Get started with columnstore for real-time operational analytics](<../get_started_with_columnstore_for_real_time_op/_index.md>).

- For more usage scenarios for columnstore indexes, see [Choose the best columnstore index for your needs](<../columnstore_indexes_design_guidance/02_Choose_the_best_columnstore_index.md#choose-the-best-columnstore-index-for-your-needs>).

### How do I choose between a rowstore index and a columnstore index?

Rowstore indexes perform best on queries that seek into the data, when searching for a particular value, or for queries on a small range of values. Use rowstore indexes with transactional workloads because they tend to require mostly table seeks instead of table scans.

Columnstore indexes give high performance gains for analytic queries that scan large amounts of data, especially on large tables. Use columnstore indexes on data warehousing and analytics workloads, especially on fact tables, because they tend to require full table scans rather than table seeks.

Ordered clustered columnstore indexes improve performance for queries based on ordered column predicates. Ordered columnstore indexes can improve row-group elimination, which can deliver performance improvements by skipping row groups altogether. For more information, see [Performance tuning with ordered columnstore indexes](<../ordered_columnstore_indexes/_index.md>). For ordered columnstore index availability, see [Ordered column index availability](<04_Ordered_columnstore_indexes.md#ordered-columnstore-index-availability>).

### Can I combine rowstore and columnstore on the same table?

Yes. Beginning with SQL Server 2016 (13.x), you can create an updatable nonclustered columnstore index on a rowstore table. The columnstore index stores a copy of the selected columns, so you need extra space for this data, but the selected data is compressed on average 10 times. You can run analytics on the columnstore index and transactions on the rowstore index at the same time. The columnstore is updated when data changes in the rowstore table, so both indexes work against the same data.

Beginning with SQL Server 2016 (13.x), you can have one or more nonclustered rowstore indexes on a columnstore index and perform efficient table seeks on the underlying columnstore. Other options become available too. For example, you can enforce uniqueness by using a `UNIQUE` constraint on the rowstore table. Because a nonunique value fails to insert into the rowstore table, the Database Engine can't insert the value into the columnstore.
