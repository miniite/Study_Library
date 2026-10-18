---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_fulltext_index_transact_sql/02_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-fulltext-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE FULLTEXT INDEX (Transact-SQL) - Remarks

[← Syntax + Arguments](<01_Syntax_Arguments.md>) · [Interactions of change tracking and NO POPULATION parameter →](<03_Interactions_of_change_tracking_an.md>) · section 2/4 of [CREATE FULLTEXT INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Creates a full-text index on a table or indexed view in a database in SQL Server and Azure SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-fulltext-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-fulltext-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On **xml** columns, you can create a full-text index that indexes the content of the XML elements, but ignores the XML markup. Attribute values are full-text indexed unless they are numeric values. Element tags are used as token boundaries. Well-formed XML or HTML documents and fragments containing multiple languages are supported. For more information, see [Use Full-Text Search with XML Columns](https://learn.microsoft.com/en-us/sql/relational-databases/xml/use-full-text-search-with-xml-columns).

We recommend that the index key column is an integer data type. This provides optimizations at query execution time.

CREATE FULLTEXT INDEX can't be placed inside a user transaction. This statement must be run in its own implicit transaction.

For more information about full-text indexes, see [Create and Manage Full-Text Indexes](https://learn.microsoft.com/en-us/sql/relational-databases/search/create-and-manage-full-text-indexes).
