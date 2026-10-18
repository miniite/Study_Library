---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/ordered_columnstore_indexes/01_Ordered_vs_non_ordered_columnstore"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/ordered-columnstore-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Performance tuning with ordered columnstore indexes - Ordered vs. non-ordered columnstore index

[← overview](<_index.md>) · [Reduce segment overlap and improve query performance →](<02_Reduce_segment_overlap_and_improve.md>) · section 1/5 of [Performance tuning with ordered columnstore indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn more about how ordered columnstore indexes can benefit query performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/ordered-columnstore-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/ordered-columnstore-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In a columnstore index, the data in each column of each rowgroup is compressed into a separate segment. Each segment contains metadata describing its minimum and maximum values, so the query execution process can skip segments that fall outside the bounds of the query predicate.

When a columnstore index isn't ordered, the index builder doesn't sort the data before compressing it into segments. That means that segments with overlapping value ranges can occur, causing queries to read more segments to obtain the required data. As a result, queries can take longer to finish.

When you create an ordered columnstore index by specifying the `ORDER` clause in the [CREATE COLUMNSTORE INDEX](<../create_columnstore_index_transact_sql/_index.md>) statement, the Database Engine sorts the data in each segment of each order column before the index builder compresses the data into segments. With sorted data, segment overlapping is reduced or eliminated, allowing queries to use a more efficient segment elimination and thus faster performance because there are fewer segments and less data to read.

<a id="reduce-segment-overlap"></a>
