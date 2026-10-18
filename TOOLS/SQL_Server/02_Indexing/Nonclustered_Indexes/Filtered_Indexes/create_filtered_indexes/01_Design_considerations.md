---
id: "TOOLS/SQL_Server/02_Indexing/Nonclustered_Indexes/Filtered_Indexes/create_filtered_indexes/01_Design_considerations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Nonclustered_Indexes/Filtered_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/create-filtered-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create filtered indexes - Design considerations

[← overview](<_index.md>) · [Limitations →](<02_Limitations.md>) · section 1/4 of [Create filtered indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - A filtered index is an optimized disk-based rowstore nonclustered index especially suited to cover queries that select from a well-defined subset of data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/create-filtered-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/create-filtered-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a column only has a few relevant values for queries, you can create a filtered index on the subset of values. The resulting index will be smaller and cost less to maintain than a full-table nonclustered index defined on the same key columns.

For example, consider a filtered index in the following data scenarios. In each case, the `WHERE` clause of the query should be a subset of the `WHERE` clause of the filtered index, to benefit from the filtered index.

- When the values in a column are mostly `NULL` and the query selects only from the non-NULL values. You can create a filtered index for the non-NULL data rows.
- When rows in a table are marked as processed by a recurring workflow or queue process. Over time, most rows in the table will be marked as processed. A filtered index on rows that aren't yet processed would benefit the recurring query that looks for rows that aren't yet processed.
- When a table has heterogeneous data rows. You can create a filtered index for one or more categories of data. This can improve the performance of queries on these data rows by narrowing the focus of a query to a specific area of the table. Again, the resulting index will be smaller and cost less to maintain than a full-table nonclustered index.

<a id="Restrictions"></a>
