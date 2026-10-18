---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/alter_fulltext_index_transact_sql/05_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-fulltext-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ALTER FULLTEXT INDEX (Transact-SQL) - Examples

[← Change the search property list causes rebuilding the index](<04_Change_the_search_property_list_ca.md>) · [overview ↑](<_index.md>) · section 5/5 of [ALTER FULLTEXT INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Changes the properties of a full-text index in SQL Server and Azure SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-fulltext-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-fulltext-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### A. Set manual change tracking

The following example sets manual change tracking on the full-text index on the `JobCandidate` table.

```sql
USE AdventureWorks2022;
GO
ALTER FULLTEXT INDEX ON HumanResources.JobCandidate
   SET CHANGE_TRACKING MANUAL;
GO
```

### B. Associate a property list with a full-text index

**Applies to**: SQL Server 2012 (11.x) and later versions.

The following example associates the `DocumentPropertyList` property list with the full-text index on the `Production.Document` table. This ALTER FULLTEXT INDEX statement starts a full population, which is the default behavior of the SET SEARCH PROPERTY LIST clause.

> **Note**
> For an example that creates the `DocumentPropertyList` property list, see [CREATE SEARCH PROPERTY LIST (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-search-property-list-transact-sql).

```sql
USE AdventureWorks2022;
GO
ALTER FULLTEXT INDEX ON Production.Document
   SET SEARCH PROPERTY LIST DocumentPropertyList;
GO
```

### C. Remove a search property list

**Applies to**: SQL Server 2012 (11.x) and later versions.

The following example removes the `DocumentPropertyList` property list from the full-text index on the `Production.Document`. In this example, there's no hurry for removing the properties from the index, so the WITH NO POPULATION option is specified. However, property-level searching is longer allowed against this full-text index.

```sql
USE AdventureWorks2022;
GO
ALTER FULLTEXT INDEX ON Production.Document
   SET SEARCH PROPERTY LIST OFF WITH NO POPULATION;
GO
```

### D. Start a full population

The following example starts a full population on the full-text index on the `JobCandidate` table.

```sql
USE AdventureWorks2022;
GO
ALTER FULLTEXT INDEX ON HumanResources.JobCandidate
   START FULL POPULATION;
GO
```

## Related content

- [sys.fulltext_indexes (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-fulltext-indexes-transact-sql)
- [CREATE FULLTEXT INDEX (Transact-SQL)](<../create_fulltext_index_transact_sql/_index.md>)
- [DROP FULLTEXT INDEX (Transact-SQL)](<../drop_fulltext_index_transact_sql.md>)
- [Full-Text Search](https://learn.microsoft.com/en-us/sql/relational-databases/search/full-text-search)
- [Populate Full-Text Indexes](https://learn.microsoft.com/en-us/sql/relational-databases/search/populate-full-text-indexes)
