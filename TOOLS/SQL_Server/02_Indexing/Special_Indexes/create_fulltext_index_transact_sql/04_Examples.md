---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_fulltext_index_transact_sql/04_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-fulltext-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE FULLTEXT INDEX (Transact-SQL) - Examples

[← Interactions of change tracking and NO POPULATION parameter](<03_Interactions_of_change_tracking_an.md>) · [overview ↑](<_index.md>) · section 4/4 of [CREATE FULLTEXT INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Creates a full-text index on a table or indexed view in a database in SQL Server and Azure SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-fulltext-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-fulltext-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### A. Create a unique index, a full-text catalog, and a full-text index

The following example creates a unique index on the `JobCandidateID` column of the `HumanResources.JobCandidate` table of the AdventureWorks2025 sample database. The example then creates a default full-text catalog, `ft`. Finally, the example creates a full-text index on the `Resume` column, using the `ft` catalog and the system stoplist.

```sql
CREATE UNIQUE INDEX ui_ukJobCand ON HumanResources.JobCandidate(JobCandidateID);
CREATE FULLTEXT CATALOG ft AS DEFAULT;
CREATE FULLTEXT INDEX ON HumanResources.JobCandidate(Resume)
   KEY INDEX ui_ukJobCand
   WITH STOPLIST = SYSTEM;
GO
```

### B. Create a full-text index on several table columns

The following example creates a full-text catalog, `production_catalog`, in the `AdventureWorks` sample database. The example then creates a full-text index that uses this new catalog. The full-text index is on the `ReviewerName`, `EmailAddress`, and `Comments` columns of the `Production.ProductReview`. For each column, the example specifies the LCID of English, `1033`, which is the language of the data in the columns. This full-text index uses an existing unique key index, `PK_ProductReview_ProductReviewID`. As recommended, this index key is on an integer column, `ProductReviewID`.

```sql
CREATE FULLTEXT CATALOG production_catalog;
GO

CREATE FULLTEXT INDEX ON Production.ProductReview (
    ReviewerName LANGUAGE 1033,
    EmailAddress LANGUAGE 1033,
    Comments LANGUAGE 1033
) KEY INDEX PK_ProductReview_ProductReviewID ON production_catalog;
GO
```

### C. Create a full-text index with a search property list without populating it

The following example creates a full-text index on the `Title`, `DocumentSummary`, and `Document` columns of the `Production.Document` table. The example specifies the LCID of English, `1033`, which is the language of the data in the columns. This full-text index uses the default full-text catalog and an existing unique key index, `PK_Document_DocumentID`. As recommended, this index key is on an integer column, `DocumentID`.

The example specifies the SYSTEM stoplist. It also specifies a search property list, `DocumentPropertyList`; for an example that creates this property list, see [CREATE SEARCH PROPERTY LIST (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-search-property-list-transact-sql).

The example specifies that change tracking is off with no population. Later, during off-peak hours, the example uses an ALTER FULLTEXT INDEX statement to start a full population on the new index and enable automatic change tracking.

```sql
CREATE FULLTEXT INDEX ON Production.Document (
    Title LANGUAGE 1033,
    DocumentSummary LANGUAGE 1033,
    Document TYPE COLUMN FileExtension LANGUAGE 1033
) KEY INDEX PK_Document_DocumentID
WITH STOPLIST = SYSTEM,
    SEARCH PROPERTY LIST = DocumentPropertyList,
    CHANGE_TRACKING OFF,
    NO POPULATION;
GO
```

Later, at an off-peak time, the index is populated:

```sql
ALTER FULLTEXT INDEX ON Production.Document SET CHANGE_TRACKING AUTO;
GO
```

## Related content

- [Create and manage full-text indexes](https://learn.microsoft.com/en-us/sql/relational-databases/search/create-and-manage-full-text-indexes)
- [ALTER FULLTEXT INDEX (Transact-SQL)](<../alter_fulltext_index_transact_sql/_index.md>)
- [DROP FULLTEXT INDEX (Transact-SQL)](<../drop_fulltext_index_transact_sql.md>)
- [Full-Text Search](https://learn.microsoft.com/en-us/sql/relational-databases/search/full-text-search)
- [GRANT (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/grant-transact-sql)
- [sys.fulltext_indexes (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-fulltext-indexes-transact-sql)
- [Search document properties with search property lists](https://learn.microsoft.com/en-us/sql/relational-databases/search/search-document-properties-with-search-property-lists)
