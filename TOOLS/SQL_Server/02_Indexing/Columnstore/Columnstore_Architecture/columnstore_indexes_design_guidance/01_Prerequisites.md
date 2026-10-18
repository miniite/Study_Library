---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_design_guidance/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-design-guidance"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Columnstore indexes - design guidance - Prerequisites

[← overview](<_index.md>) · [Choose the best columnstore index for your needs →](<02_Choose_the_best_columnstore_index.md>) · section 1/9 of [Columnstore indexes - design guidance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - High-level recommendations for designing columnstore indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-design-guidance](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-design-guidance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article assumes you are familiar with columnstore architecture and terminology. For more information, see [Columnstore indexes: Overview](<../columnstore_indexes_overview/_index.md>) and [Columnstore Index Architecture](<../../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>).

### Know your data requirements

Before designing a columnstore index, understand as much as possible about your data requirements. For example, think through the answers to these questions:

- How large is my table?
- Do my queries mostly perform analytics that scan large ranges of values?  Columnstore indexes are designed to work well for large range scans rather than looking up specific values.
- Does my workload perform lots of updates and deletes? Columnstore indexes work well when the data is stable. Queries should be updating and deleting less than 10% of the rows.
- Do I have fact and dimension tables for a data warehouse?
- Do I need to perform analytics on a transactional workload? If so, see the [columnstore design guidance for real-time operational analytics](#use-a-nonclustered-columnstore-index-for-real-time-analytics).

You might not need a columnstore index. Rowstore (or B-tree) tables with heaps or clustered indexes perform best on queries that seek into the data, searching for a particular value, or for queries on a small range of values. Use rowstore indexes with transactional workloads since they tend to require mostly table seeks instead of large range table scans.
