---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_what_s_new/06_SQL_Server_2012_11_x"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What's new in columnstore indexes - SQL Server 2012 (11.x)

[← SQL Server 2014 (12.x)](<05_SQL_Server_2014_12_x.md>) · [Related content →](<07_Related_content.md>) · section 6/7 of [What's new in columnstore indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - This article explains features by version and the latest new features of SQL Server columnstore indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server 2012 (11.x) introduced the nonclustered columnstore index as another index type on rowstore tables and batch processing for queries on columnstore data.

- A rowstore table can have one nonclustered columnstore index.
- The columnstore index is read-only. After you create the columnstore index, you can't update the table by `INSERT`, `DELETE`, and `UPDATE` operations; to perform these operations you must drop the index, update the table and rebuild the columnstore index. You can load additional data into the table by using partition switching. The advantage of partition switching is you can load data without dropping and rebuilding the columnstore index.
- The columnstore index always requires extra storage, typically an additional 10% over rowstore, because it stores a copy of the data.
- Batch processing provides 2x or better query performance, but it's only available for parallel query execution.
