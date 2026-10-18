---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/reorganize_and_rebuild_indexes/08_Index_maintenance_methods_reorgani"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize index maintenance to improve query performance and reduce resource consumption - Index maintenance methods: reorganize and rebuild - Considerations specific to reorganizing a columnstore index

[← Index maintenance methods: reorganize and rebuild - Considerations specific to rebuilding a columnstore index](<07_Index_maintenance_methods_reorgani.md>) · [What to consider before performing index maintenance →](<09_What_to_consider_before_performing.md>) · section 8/13 of [Optimize index maintenance to improve query performance and reduce resource consumption](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/13)** - This article describes index maintenance concepts, and a recommended strategy to maintain indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When reorganizing a columnstore index, the Database Engine compresses each closed row group in delta store into columnstore as a compressed row group. Starting with SQL Server 2016 (13.x) and in Azure SQL Database, the `REORGANIZE` command performs the following additional defragmentation optimizations online:

- Physically removes rows from a row group when 10% or more of the rows are logically deleted. For example, if a compressed row group of 1 million rows has 100,000 rows deleted, the Database Engine removes the deleted rows and recompress the row group with 900,000 rows, reducing storage footprint.
- Combines one or more compressed row groups to increase rows per rowgroup, up to the maximum of 1,048,576 rows. For example, if you bulk insert five batches of 102,400 rows each, you get five compressed row groups. If you run `REORGANIZE`, these row groups are merged into one compressed rowgroup with 512,000 rows. This assumes there were no dictionary size or memory limitations.
- The Database Engine attempts to combine row groups in which 10% or more of the rows are marked as deleted with other row groups. For example, row group 1 is compressed and has 500,000 rows, while rowgroup 21 is compressed and has 1,048,576 rows. Rowgroup 21 has 60% of its rows marked as deleted, which leaves 409,830 rows. The Database Engine favors combining these two row groups to compress a new row group that has 909,830 rows.

After performing data loads, you can have multiple small row groups in the delta store. You can use `ALTER INDEX REORGANIZE` to force these row groups into columnstore, and then combine smaller compressed row groups into larger compressed row groups. The reorganize operation also removes rows that are marked as deleted in the columnstore.

> **Note**
> Reorganizing a columnstore index using Management Studio combines compressed row groups together, but doesn't force all row groups to be compressed into the columnstore. Closed row groups are compressed, but open row groups aren't compressed into columnstore.
> To forcibly compress all row groups, use the Transact-SQL [example](#TsqlProcedureReorg) that includes `COMPRESS_ALL_ROW_GROUPS = ON`.
