---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/drop_fulltext_index_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-fulltext-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# DROP FULLTEXT INDEX (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-fulltext-index-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - DROP FULLTEXT INDEX (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-fulltext-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-fulltext-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  Removes a full-text index from a specified table or indexed view.  
  
 ![](<../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)  
  
## Syntax  
  
```syntaxsql
DROP FULLTEXT INDEX ON table_name  
```  
  
## Arguments
 *table_name*  
 Is the name of the table or indexed view containing the full-text index to be removed.  
  
## Remarks  
 You do not need to drop all columns from the full-text index before using the DROP FULLTEXT INDEX command.  
  
## Permissions  
 The user must have ALTER permission on the table or indexed view, or be a member of the **sysadmin** fixed server role, or **db_owner** or **db_ddladmin** fixed database roles.  
  
## Examples  
 The following example drops the full-text index that exists on the `JobCandidate` table.  
  
```sql  
USE AdventureWorks2022;  
GO  
DROP FULLTEXT INDEX ON HumanResources.JobCandidate;  
GO  
```  
  
## Related content

- [sys.fulltext_indexes (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-fulltext-indexes-transact-sql)
- [ALTER FULLTEXT INDEX (Transact-SQL)](<alter_fulltext_index_transact_sql/_index.md>)
- [CREATE FULLTEXT INDEX (Transact-SQL)](<create_fulltext_index_transact_sql/_index.md>)
- [Full-Text Search](https://learn.microsoft.com/en-us/sql/relational-databases/search/full-text-search)
