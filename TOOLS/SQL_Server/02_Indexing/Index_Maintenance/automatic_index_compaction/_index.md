---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/automatic_index_compaction"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic index compaction

**Learn page, split into 8 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction)

<!-- explainer:start -->
> **From Microsoft Learn** - Describes the automatic index compaction feature in the SQL Server database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)<sup>[AUTD](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy#always-up-to-date-update-policy)</sup> ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Automatic index compaction helps you reduce the consumption of storage space, disk I/O, CPU, memory, and improve workload performance without investing time and effort into index maintenance jobs. Index compaction is performed continuously and with low overhead as the data in the database changes.

For answers to common questions, see [Frequently asked questions (FAQ)](#frequently-asked-questions-faq).

## Sections (read in order)

1. [Enable and disable](<01_Enable_and_disable.md>)
2. [Benefits and considerations](<02_Benefits_and_considerations.md>)
3. [How it works](<03_How_it_works.md>)
4. [When to use index compaction, reorganization, or rebuild](<04_When_to_use_index_compaction_reorg.md>)
5. [Page density and index fragmentation](<05_Page_density_and_index_fragmentati.md>)
6. [Monitor automatic index compaction](<06_Monitor_automatic_index_compaction.md>)
7. [Frequently asked questions (FAQ)](<07_Frequently_asked_questions_FAQ.md>)
8. [Examples](<08_Examples.md>)
