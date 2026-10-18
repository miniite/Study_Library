---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_fulltext_index_transact_sql/01_Syntax_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-fulltext-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE FULLTEXT INDEX (Transact-SQL) - Syntax + Arguments

[← overview](<_index.md>) · [Remarks →](<02_Remarks.md>) · section 1/4 of [CREATE FULLTEXT INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Creates a full-text index on a table or indexed view in a database in SQL Server and Azure SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-fulltext-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-fulltext-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Syntax

```syntaxsql
CREATE FULLTEXT INDEX ON table_name
   [ ( { column_name
             [ TYPE COLUMN type_column_name ]
             [ LANGUAGE language_term ]
             [ STATISTICAL_SEMANTICS ]
        } [ , ...n ]
      ) ]
    KEY INDEX index_name
    [ ON <catalog_filegroup_option> ]
    [ WITH ( <with_option> [ , ...n ] ) ]
[;]

<catalog_filegroup_option>::=
 {
    fulltext_catalog_name
 | ( fulltext_catalog_name , FILEGROUP filegroup_name )
 | ( FILEGROUP filegroup_name , fulltext_catalog_name )
 | ( FILEGROUP filegroup_name )
 }

<with_option>::=
 {
   CHANGE_TRACKING [ = ] { MANUAL | AUTO | OFF [ , NO POPULATION ] }
 | STOPLIST [ = ] { OFF | SYSTEM | stoplist_name }
 | SEARCH PROPERTY LIST [ = ] property_list_name
 }
```

#### *table_name*

The name of the table or indexed view that contains the column or columns included in the full-text index.

#### *column_name*

The name of the column included in the full-text index. Only columns of type **char**, **varchar**, **nchar**, **nvarchar**, **text**, **ntext**, **image**, **xml**, and **varbinary(max)** can be indexed for full-text search. To specify multiple columns, repeat the *column_name* clause as follows:

CREATE FULLTEXT INDEX ON *table_name* (*column_name1* [...], *column_name2* [...]) ...

#### TYPE COLUMN *type_column_name*

Specifies the name of a table column, *type_column_name*, which is used to hold the document type for a **varbinary(max)** or **image** document. This column, known as the type column, contains a user-supplied file extension (.doc, .pdf, .xls, and so forth). The type column must be of type **char**, **nchar**, **varchar**, or **nvarchar**.

Specify TYPE COLUMN *type_column_name* only if *column_name* specifies a **varbinary(max)** or **image** column, in which data is stored as binary data; otherwise, SQL Server returns an error.

> **Note**
> At indexing time, the Full-Text Engine uses the abbreviation in the type column of each table row to identify which full-text search filter to use for the document in *column_name*. The filter loads the document as a binary stream, removes the formatting information, and sends the text from the document to the word-breaker component. For more information, see [Configure and Manage Filters for Search](https://learn.microsoft.com/en-us/sql/relational-databases/search/configure-and-manage-filters-for-search).

#### LANGUAGE *language_term*

The language of the data stored in *column_name*.

*language_term* is optional and can be specified as a string, integer, or hexadecimal value corresponding to the locale identifier (LCID) of a language. If no value is specified, the default language of the SQL Server instance is used.

If *language_term* is specified, the language it represents is used to index data stored in **char**, **nchar**, **varchar**, **nvarchar**, **text**, and **ntext** columns. This language is the default language used at query time if *language_term* isn't specified as part of a full-text predicate against the column.

When specified as a string, *language_term* corresponds to the alias column value in the `sys.syslanguages` system table. The string must be enclosed in single quotation marks, as in **'**_language\_term_**'**. When specified as an integer, *language_term* is the actual LCID that identifies the language. When specified as a hexadecimal value, *language_term* is `0x` followed by the hex value of the LCID. The hex value must not exceed eight digits, including leading zeros.

If the value is in double-byte character set (DBCS) format, SQL Server converts it to Unicode.

Resources, such as word breakers and stemmers, must be enabled for the language specified as *language_term*. If such resources don't support the specified language, SQL Server returns an error.

Use the `sp_configure` stored procedure to access information about the default full-text language of the Microsoft SQL Server instance. For more information, see [sp_configure (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-configure-transact-sql).

For non-BLOB and non-XML columns containing text data in multiple languages, or for cases when the language of the text stored in the column is unknown, it might be appropriate for you to use the neutral (`0x0`) language resource. However, first you should understand the possible consequences of using the neutral (`0x0`) language resource. For information about the possible solutions and consequences of using the neutral (`0x0`) language resource, see [Choose a Language When Creating a Full-Text Index](https://learn.microsoft.com/en-us/sql/relational-databases/search/choose-a-language-when-creating-a-full-text-index).

For documents stored in XML- or BLOB-type columns, the language encoding within the document is used at indexing time. For example, in XML columns, the `xml:lang` attribute in XML documents identifies the language. At query time, the value previously specified in *language_term* becomes the default language used for full-text queries unless *language_term* is specified as part of a full-text query.

#### STATISTICAL_SEMANTICS

**Applies to**: SQL Server (SQL Server 2012 (11.x) and later)

Creates the additional key phrase and document similarity indexes that are part of statistical semantic indexing. For more information, see [Semantic Search (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/search/semantic-search-sql-server).

#### KEY INDEX *index_name*

The name of the unique key index on *table_name*. The KEY INDEX must be a unique, single-key, non-nullable column. Select the smallest unique key index for the full-text unique key.  For the best performance, we recommend an integer data type for the full-text key.

#### *fulltext_catalog_name*

The full-text catalog used for the full-text index. The catalog must already exist in the database. This clause is optional. If it isn't specified, a default catalog is used. If no default catalog exists, SQL Server returns an error.

#### FILEGROUP *filegroup_name*

Creates the specified full-text index on the specified filegroup. The filegroup must already exist. If the FILEGROUP clause isn't specified, the full-text index is placed in the same filegroup as base table or view for a nonpartitioned table, or in the primary filegroup for a partitioned table.

#### CHANGE_TRACKING [ = ] { MANUAL | AUTO | OFF [ , NO POPULATION ] *}*

Specifies whether changes (updates, deletes or inserts) made to table columns that are covered by the full-text index will be propagated by SQL Server to the full-text index. Data changes through WRITETEXT and UPDATETEXT aren't reflected in the full-text index, and aren't picked up with change tracking.

- MANUAL

  Specifies that the tracked changes must be propagated manually by calling the ALTER FULLTEXT INDEX ... START UPDATE POPULATION Transact-SQL statement (*manual population*). You can use SQL Server Agent to call this Transact-SQL statement periodically.

- AUTO

  Specifies that the tracked changes are propagated automatically as data is modified in the base table (*automatic population*). Although changes are propagated automatically, these changes might not be reflected immediately in the full-text index. AUTO is the default.

#### OFF [ , NO POPULATION ]

Specifies that SQL Server doesn't keep a list of changes to the indexed data. When NO POPULATION isn't specified, SQL Server populates the index fully after it is created.

The NO POPULATION option can be used only when CHANGE_TRACKING is OFF. When NO POPULATION is specified, SQL Server doesn't populate an index after it is created. The index is only populated after the user executes the ALTER FULLTEXT INDEX command with the START FULL POPULATION or START INCREMENTAL POPULATION clause.

#### STOPLIST [ = ] { OFF | SYSTEM | *stoplist_name* }

Associates a full-text stoplist with the index. The index isn't populated with any tokens that are part of the specified stoplist. If STOPLIST isn't specified, SQL Server associates the system full-text stoplist with the index.

- OFF

  Specifies that no stoplist is associated with the full-text index.

- SYSTEM

  Specifies that the default full-text system STOPLIST should be used for this full-text index.

- *stoplist_name*

  Specifies the name of the stoplist to be associated with the full-text index.

#### SEARCH PROPERTY LIST [ = ] *property_list_name*

**Applies to**: SQL Server (SQL Server 2012 (11.x) and later)

Associates a search property list with the index.

- OFF

  Specifies that no property list is associated with the full-text index.

- *property_list_name*

  Specifies the name of the search property list to associate with the full-text index.
