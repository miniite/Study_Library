---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/sql_server_index_design_guide"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index architecture and design guide

**Learn page, split into 16 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about designing efficient indexes in SQL Server and Azure SQL to achieve good database and application performance. Read about index architecture and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Designing efficient indexes is key to achieving good database and application performance. A lack of indexes, over-indexing, or poorly designed indexes are top sources of database performance problems.

This guide describes index architecture and fundamentals, and provides best practices to help you design effective indexes to meet the needs of your applications.

For more information about available index types, see [Indexes](<../indexes.md>).

This guide covers the following types of indexes:

| Primary storage format | Index type |
| --- | --- |
| **Disk-based rowstore** | |
| | Clustered |
| | Nonclustered |
| | Unique |
| | Filtered |
| **Columnstore** | |
| | Clustered columnstore |
| | Nonclustered columnstore |
| **Memory-optimized** | |
| | Hash |
| | Memory-optimized nonclustered |

For information about XML indexes, see [XML indexes (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/xml/xml-indexes-sql-server) and [Selective XML indexes (SXI)](https://learn.microsoft.com/en-us/sql/relational-databases/xml/selective-xml-indexes-sxi).

For information about spatial indexes, see [Spatial Indexes Overview](https://learn.microsoft.com/en-us/sql/relational-databases/spatial/spatial-indexes-overview).

For information about full-text indexes, see [Populate Full-Text Indexes](https://learn.microsoft.com/en-us/sql/relational-databases/search/populate-full-text-indexes).

## Sections (read in order)

1. [Index basics](<01_Index_basics.md>)
2. [General index design guidelines - Database considerations](<02_General_index_design_guidelines_Da.md>)
3. [General index design guidelines - Query considerations](<03_General_index_design_guidelines_Qu.md>)
4. [General index design guidelines - Column considerations](<04_General_index_design_guidelines_Co.md>)
5. [General index design guidelines - Index characteristics](<05_General_index_design_guidelines_In.md>)
6. [General index design guidelines - Index placement on filegroups or partitions schemes](<06_General_index_design_guidelines_In.md>)
7. [General index design guidelines - Index sort order design guidelines](<07_General_index_design_guidelines_In.md>)
8. [Clustered index design guidelines](<08_Clustered_index_design_guidelines.md>)
9. [Nonclustered index design guidelines](<09_Nonclustered_index_design_guidelin.md>)
10. [Unique index design guidelines](<10_Unique_index_design_guidelines.md>)
11. [Filtered index design guidelines](<11_Filtered_index_design_guidelines.md>)
12. [Columnstore index architecture](<12_Columnstore_index_architecture.md>)
13. [Memory-optimized hash index design guidelines](<13_Memory_optimized_hash_index_design.md>)
14. [Memory-optimized nonclustered index design guidelines](<14_Memory_optimized_nonclustered_inde.md>)
15. [Index metadata](<15_Index_metadata.md>)
16. [Related content](<16_Related_content.md>)
