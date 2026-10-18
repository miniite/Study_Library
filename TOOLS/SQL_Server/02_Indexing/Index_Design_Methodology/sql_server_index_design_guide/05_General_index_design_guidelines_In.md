---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/05_General_index_design_guidelines_In"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index architecture and design guide - General index design guidelines - Index characteristics

[← General index design guidelines - Column considerations](<04_General_index_design_guidelines_Co.md>) · [General index design guidelines - Index placement on filegroups or partitions schemes →](<06_General_index_design_guidelines_In.md>) · section 5/16 of [Index architecture and design guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/16)** - Learn about designing efficient indexes in SQL Server and Azure SQL to achieve good database and application performance. Read about index architecture and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you determine that an index is appropriate for a query, you can select the type of index that best fits your situation. Index characteristics include:

- Clustered or nonclustered
- Unique or nonunique
- Single column or multicolumn
- Ascending or descending order for the key columns in the index
- All rows or filtered, for nonclustered indexes
- Columnstore or rowstore
- Hash or nonclustered for memory-optimized tables

<a id="Index_placement"></a>
