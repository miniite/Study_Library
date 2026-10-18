---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_vector_index_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE VECTOR INDEX (Transact-SQL)

**Learn page, split into 8 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - CREATE VECTOR INDEX creates an index on vector data to allow approximate nearest neighbor search.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2025 (17.x) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Create an approximate index on a vector column to improve performance of nearest neighbors searches. To learn more about how vector indexing and vector search works, and the differences between exact and approximate search, see [Vector search and vector indexes in the SQL Database Engine](https://learn.microsoft.com/en-us/sql/sql-server/ai/vectors).

## Sections (read in order)

1. [Feature availability](<01_Feature_availability.md>)
2. [Arguments](<02_Arguments.md>)
3. [Upgrade vector indexes to the latest version](<03_Upgrade_vector_indexes_to_the_late.md>)
4. [Limitations and considerations](<04_Limitations_and_considerations.md>)
5. [DML support](<05_DML_support.md>)
6. [Combining vector indexes with traditional indexes](<06_Combining_vector_indexes_with_trad.md>)
7. [Data quality and maintenance guidance for vector indexes](<07_Data_quality_and_maintenance_guida.md>)
8. [Examples](<08_Examples.md>)
