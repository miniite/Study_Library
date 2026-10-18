---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/automatic_index_compaction/01_Enable_and_disable"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic index compaction - Enable and disable

[← overview](<_index.md>) · [Benefits and considerations →](<02_Benefits_and_considerations.md>) · section 1/8 of [Automatic index compaction](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Describes the automatic index compaction feature in the SQL Server database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Automatic index compaction is disabled by default. You can enable or disable it for a database by running the following Transact-SQL statements.

- Enable automatic index compaction:

  ```sql
  ALTER DATABASE [database-name-placeholder]
  SET AUTOMATIC_INDEX_COMPACTION = ON;
  ```

- Disable automatic index compaction:

  ```sql
  ALTER DATABASE [database-name-placeholder]
  SET AUTOMATIC_INDEX_COMPACTION = OFF;
  ```

To see if automatic index compaction is enabled, use the [sys.databases](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-databases-transact-sql) catalog view. For example, to see which databases have automatic index compaction enabled, run the following query:

```sql
SELECT database_id,
       name,
       is_automatic_index_compaction_on
FROM sys.databases;
```

You can also use the [DATABASEPROPERTYEX](https://learn.microsoft.com/en-us/sql/t-sql/functions/databasepropertyex-transact-sql) function to check the `IsAutomaticIndexCompactionOn` property.
