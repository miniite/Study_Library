---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/alter_fulltext_index_transact_sql/03_Interactions_of_change_tracking_an"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-fulltext-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ALTER FULLTEXT INDEX (Transact-SQL) - Interactions of change tracking and NO POPULATION parameter

[← Remarks](<02_Remarks.md>) · [Change the search property list causes rebuilding the index →](<04_Change_the_search_property_list_ca.md>) · section 3/5 of [ALTER FULLTEXT INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Changes the properties of a full-text index in SQL Server and Azure SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-fulltext-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-fulltext-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Whether the full-text index is populated depends on whether change-tracking is enabled and whether WITH NO POPULATION is specified in the ALTER FULLTEXT INDEX statement. The following table summarizes the result of their interaction.

| Change tracking | WITH NO POPULATION | Result |
| --- | --- | --- |
| Not enabled | Not specified | A full population is performed on the index. |
| Not enabled | Specified | No population of the index occurs until an ALTER FULLTEXT INDEX...START POPULATION statement is issued. |
| Enabled | Specified | An error is raised, and the index isn't altered. |
| Enabled | Not specified | A full population is performed on the index. |

For more information about populating full-text indexes, see [Populate Full-Text Indexes](https://learn.microsoft.com/en-us/sql/relational-databases/search/populate-full-text-indexes).
