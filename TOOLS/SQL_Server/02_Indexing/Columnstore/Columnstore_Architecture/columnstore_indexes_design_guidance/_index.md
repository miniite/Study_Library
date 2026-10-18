---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_design_guidance"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-design-guidance"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Columnstore indexes - design guidance

**Learn page, split into 9 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-design-guidance)

<!-- explainer:start -->
> **From Microsoft Learn** - High-level recommendations for designing columnstore indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-design-guidance](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-design-guidance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

High-level recommendations for designing columnstore indexes. A few good design decisions help you achieve the high data compression and query performance that columnstore indexes are designed to provide.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Choose the best columnstore index for your needs](<02_Choose_the_best_columnstore_index.md>)
3. [Use a clustered columnstore index for large data warehouse tables](<03_Use_a_clustered_columnstore_index.md>)
4. [Use an ordered columnstore index for large data warehouse tables](<04_Use_an_ordered_columnstore_index_f.md>)
5. [Add B-tree nonclustered indexes for efficient table seeks](<05_Add_B_tree_nonclustered_indexes_fo.md>)
6. [Use a nonclustered columnstore index for real-time analytics](<06_Use_a_nonclustered_columnstore_ind.md>)
7. [Use table partitions for data management and query performance](<07_Use_table_partitions_for_data_mana.md>)
8. [Choose the appropriate data compression method](<08_Choose_the_appropriate_data_compre.md>)
9. [Use optimizations when you convert a rowstore table to a columnstore index](<09_Use_optimizations_when_you_convert.md>)
