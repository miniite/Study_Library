---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_fulltext_index_transact_sql/03_Interactions_of_change_tracking_an"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-fulltext-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE FULLTEXT INDEX (Transact-SQL) - Interactions of change tracking and NO POPULATION parameter

[← Remarks](<02_Remarks.md>) · [Examples →](<04_Examples.md>) · section 3/4 of [CREATE FULLTEXT INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Creates a full-text index on a table or indexed view in a database in SQL Server and Azure SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-fulltext-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-fulltext-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Whether the full-text index is populated depends on whether change-tracking is enabled and whether WITH NO POPULATION is specified in the ALTER FULLTEXT INDEX statement. The following table summarizes the result of their interaction.

| Change Tracking | WITH NO POPULATION | Result |
| --- | --- | --- |
| Not Enabled | Not specified | A full population is performed on the index. |
| Not Enabled | Specified | No population of the index occurs until an ALTER FULLTEXT INDEX...START POPULATION statement is issued. |
| Enabled | Specified | An error is raised, and the index isn't altered. |
| Enabled | Not specified | A full population is performed on the index. |

For more information about populating full-text indexes, see [Populate Full-Text Indexes](https://learn.microsoft.com/en-us/sql/relational-databases/search/populate-full-text-indexes).

## Permissions

User must have `REFERENCES` permission on the full-text catalog and have `ALTER` permission on the table or indexed view, or be a member of the `sysadmin` fixed server role, or `db_owner`, or `db_ddladmin` fixed database roles.

If `SET STOPLIST` is specified, the user must have REFERENCES permission on the specified stoplist. The owner of the STOPLIST can grant this permission.

> **Note**
> The public is granted REFERENCE permission to the default stoplist that is shipped with SQL Server.
