---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_json_index_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-json-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE JSON INDEX (Transact-SQL)

**Learn page, split into 4 sections** · `language-reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-json-index-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - Creates a JSON index on a specified table and column.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-json-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-json-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2025 (17.x) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Creates a JSON index on a specified table and column.

JSON indexes:

- Can be created before there's data in the table.
- Can be created on tables in another database by specifying a qualified database name.
- Require the table to have a clustered primary key.
- Can't be specified on indexed views.

![](<../../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Sections (read in order)

1. [Syntax + Arguments](<01_Syntax_Arguments.md>)
2. [Predicates supported with a JSON index](<02_Predicates_supported_with_a_JSON_i.md>)
3. [Limitations](<03_Limitations.md>)
4. [Examples](<04_Examples.md>)
