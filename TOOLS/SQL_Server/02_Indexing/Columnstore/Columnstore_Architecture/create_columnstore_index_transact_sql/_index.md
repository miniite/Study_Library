---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/create_columnstore_index_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE COLUMNSTORE INDEX (Transact-SQL)

**Learn page, split into 12 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - CREATE COLUMNSTORE INDEX converts a rowstore table to a clustered columnstore index, or creates a nonclustered columnstore index.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Convert a rowstore table to a clustered columnstore index, or create a nonclustered columnstore index. Use a columnstore index to efficiently run real-time operational analytics on an OLTP workload, or to improve data compression and query performance for data warehousing workloads.

Follow [What's new in columnstore indexes](<../columnstore_indexes_what_s_new/_index.md>) for the latest improvements to this feature.

- Ordered clustered columnstore indexes were introduced in SQL Server 2022 (16.x). For more information, see [CREATE COLUMNSTORE INDEX](#order-for-clustered-columnstore). For ordered columnstore index availability, see [Columnstore indexes: Overview](<../columnstore_indexes_overview/04_Ordered_columnstore_indexes.md#ordered-columnstore-index-availability>).

- Starting with SQL Server 2016 (13.x), you can create the table as a clustered columnstore index. It's no longer necessary to first create a rowstore table and then convert it to a clustered columnstore index.

- For information on columnstore index design guidelines, see [Columnstore indexes - design guidance](<../columnstore_indexes_design_guidance/_index.md>).

![](<../../../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Sections (read in order)

1. [Syntax](<01_Syntax.md>)
2. [Version availability](<02_Version_availability.md>)
3. [Arguments - CREATE CLUSTERED COLUMNSTORE INDEX](<03_Arguments_CREATE_CLUSTERED_COLUMNS.md>)
4. [Arguments - WITH options](<04_Arguments_WITH_options.md>)
5. [Arguments - CREATE [NONCLUSTERED] COLUMNSTORE INDEX](<05_Arguments_CREATE_NONCLUSTERED_COLU.md>)
6. [Permissions](<06_Permissions.md>)
7. [Filtered indexes](<07_Filtered_indexes.md>)
8. [Limitations](<08_Limitations.md>)
9. [Metadata](<09_Metadata.md>)
10. [Examples: convert table from rowstore to columnstore](<10_Examples_convert_table_from_rowsto.md>)
11. [Examples for nonclustered columnstore indexes](<11_Examples_for_nonclustered_columnst.md>)
12. [Examples: Azure Synapse Analytics](<12_Examples_Azure_Synapse_Analytics.md>)
