---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_overview/02_Why_should_I_use_a_columnstore_ind"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Columnstore indexes: overview - Why should I use a columnstore index?

[← What is a columnstore index?](<01_What_is_a_columnstore_index.md>) · [When should I use a columnstore index? →](<03_When_should_I_use_a_columnstore_in.md>) · section 2/7 of [Columnstore indexes: overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - An overview on columnstore indexes. Columnstore indexes are the standard for storing and querying large data warehousing fact tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A columnstore index can provide a very high level of data compression, typically by 10 times, to significantly reduce your data warehouse storage cost. For analytics, a columnstore index offers an order of magnitude better performance than a B-tree index. Columnstore indexes are the preferred data storage format for data warehousing and analytics workloads. Starting with SQL Server 2016 (13.x), you can use columnstore indexes for real-time analytics on your operational workload.

Reasons why columnstore indexes are so fast:

- Columns store values from the same domain and commonly have similar values, which result in high compression rates. I/O bottlenecks in your system are minimized or eliminated, and memory footprint is reduced significantly.

- High compression rates improve query performance by using a smaller memory and disk footprint. In turn, query performance can improve because the Database Engine can perform more query and data operations in memory.

- Batch execution improves query performance, typically by two to four times, by processing multiple rows together.

- Queries often select only a few columns from a table, which reduces total I/O from the physical media.
