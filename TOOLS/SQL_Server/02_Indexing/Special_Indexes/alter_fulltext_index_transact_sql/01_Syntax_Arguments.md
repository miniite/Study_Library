---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/alter_fulltext_index_transact_sql/01_Syntax_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-fulltext-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ALTER FULLTEXT INDEX (Transact-SQL) - Syntax + Arguments

[← overview](<_index.md>) · [Remarks →](<02_Remarks.md>) · section 1/5 of [ALTER FULLTEXT INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Changes the properties of a full-text index in SQL Server and Azure SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-fulltext-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-fulltext-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Syntax

```syntaxsql
ALTER FULLTEXT INDEX ON table_name
   { ENABLE
   | DISABLE
   | SET CHANGE_TRACKING [ = ] { MANUAL | AUTO | OFF }
   | ADD ( column_name
           [ TYPE COLUMN type_column_name ]
           [ LANGUAGE language_term ]
           [ STATISTICAL_SEMANTICS ]
           [ , ...n ]
         )
     [ WITH NO POPULATION ]
   | ALTER COLUMN column_name
     { ADD | DROP } STATISTICAL_SEMANTICS
     [ WITH NO POPULATION ]
   | DROP ( column_name [ , ...n ] )
     [ WITH NO POPULATION ]
   | START { FULL | INCREMENTAL | UPDATE } POPULATION
   | { STOP | PAUSE | RESUME } POPULATION
   | SET STOPLIST [ = ] { OFF | SYSTEM | stoplist_name }
     [ WITH NO POPULATION ]
   | SET SEARCH PROPERTY LIST [ = ] { OFF | property_list_name }
     [ WITH NO POPULATION ]
   }
[ ; ]
```

#### *table_name*

The name of the table or indexed view that contains the column or columns included in the full-text index. Specifying database and table owner names is optional.

#### ENABLE | DISABLE

Tells SQL Server whether to gather full-text index data for *table_name*. ENABLE activates the full-text index; DISABLE turns off the full-text index. The table won't support full-text queries while the index is disabled.

Disabling a full-text index allows you to turn off change tracking but keep the full-text index, which you can reactivate at any time using ENABLE. When the full-text index is disabled, the full-text index metadata remains in the system tables. If CHANGE_TRACKING is in the enabled state (automatic or manual update) when the full-text index is disabled, the state of the index freezes, any ongoing crawl stops, and new changes to the table data aren't tracked or propagated to the index.

#### SET CHANGE_TRACKING { MANUAL | AUTO | OFF }

Specifies whether changes (updates, deletes, or inserts) made to table columns that are covered by the full-text index will be propagated by SQL Server to the full-text index. Data changes through WRITETEXT and UPDATETEXT aren't reflected in the full-text index, and aren't picked up with change tracking.

> **Note**
> For more information, see [Interactions of Change Tracking and NO POPULATION Parameter](#change-tracking-no-population).

- MANUAL

  Specifies that the tracked changes are propagated manually by calling the ALTER FULLTEXT INDEX ... START UPDATE POPULATION Transact-SQL statement (*manual population*). You can use SQL Server Agent to call this Transact-SQL statement periodically.

- AUTO

  Specifies that the tracked changes are propagated automatically as data is modified in the base table (*automatic population*). Although changes are propagated automatically, these changes might not be reflected immediately in the full-text index. AUTO is the default.

- OFF

  Specifies that SQL Server doesn't keep a list of changes to the indexed data.

#### ADD | DROP *column_name*

Specifies the columns to be added or deleted from a full-text index. The column or columns must be of type **char**, **varchar**, **nchar**, **nvarchar**, **text**, **ntext**, **image**, **xml**, **varbinary**, or **varbinary(max)**.

Use the DROP clause only on columns that have been enabled previously for full-text indexing.

Use TYPE COLUMN and LANGUAGE with the ADD clause to set these properties on the *column_name*. When a column is added, the full-text index on the table must be repopulated in order for full-text queries against this column to work.

> **Note**
> Whether the full-text index is populated after a column is added or dropped from a full-text index depends on whether change-tracking is enabled and whether WITH NO POPULATION is specified. For more information, see [Interactions of Change Tracking and NO POPULATION Parameter](#change-tracking-no-population).

#### TYPE COLUMN *type_column_name*

Specifies the name of a table column, *type_column_name*, which is used to hold the document type for a **varbinary**, **varbinary(max)**, or **image** document. This column, known as the type column, contains a user-supplied file extension (`.doc`, `.pdf`, `.xls`, and so forth). The type column must be of type **char**, **nchar**, **varchar**, or **nvarchar**.

Specify TYPE COLUMN *type_column_name* only if *column_name* specifies a **varbinary**, **varbinary(max)** or **image** column, in which data is stored as binary data; otherwise, SQL Server returns an error.

> **Note**
> At indexing time, the Full-Text Engine uses the abbreviation in the type column of each table row to identify which full-text search filter to use for the document in *column_name*. The filter loads the document as a binary stream, removes the formatting information, and sends the text from the document to the word-breaker component. For more information, see [Configure and Manage Filters for Search](https://learn.microsoft.com/en-us/sql/relational-databases/search/configure-and-manage-filters-for-search).

#### LANGUAGE *language_term*

The language of the data stored in *column_name*.

*language_term* is optional and can be specified as a string, integer, or hexadecimal value corresponding to the locale identifier (LCID) of a language. If *language_term* is specified, the language it represents is applied to all elements of the search condition. If no value is specified, the default full-text language of the SQL Server instance is used.

Use the `sp_configure` stored procedure to access information about the default full-text language of the SQL Server instance.

When specified as a string, *language_term* corresponds to the `alias` column value in the `sys.syslanguages` system table. The string must be enclosed in single quotation marks, as in '*language_term*'. When specified as an integer, *language_term* is the actual LCID that identifies the language. When specified as a hexadecimal value, *language_term* is 0x followed by the hex value of the LCID. The hex value must not exceed eight digits, including leading zeros.

If the value is in double-byte character set (DBCS) format, SQL Server converts it to Unicode.

Resources, such as word breakers and stemmers, must be enabled for the language specified as *language_term*. If such resources don't support the specified language, SQL Server returns an error.

For non-BLOB and non-XML columns containing text data in multiple languages, or for cases when the language of the text stored in the column is unknown, use the neutral (0x0) language resource. For documents stored in XML- or BLOB-type columns, the language encoding within the document is used at indexing time. For example, in XML columns, the `xml:lang` attribute in XML documents identifies the language. At query time, the value previously specified in *language_term* becomes the default language used for full-text queries unless *language_term* is specified as part of a full-text query.

#### STATISTICAL_SEMANTICS

**Applies to**: SQL Server 2012 (11.x) and later versions.

Creates the additional key phrase and document similarity indexes that are part of statistical semantic indexing. For more information, see [Semantic Search (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/search/semantic-search-sql-server).

#### [ , *...n* ]

Indicates that multiple columns may be specified for the ADD, ALTER, or DROP clauses. When multiple columns are specified, separate these columns with commas.

#### WITH NO POPULATION

Specifies that the full-text index won't be populated after an ADD or DROP column operation or a SET STOPLIST operation. The index is only populated if the user executes a START...POPULATION command.

When NO POPULATION is specified, SQL Server doesn't populate an index. The index is populated only after the user gives an ALTER FULLTEXT INDEX...START POPULATION command. When NO POPULATION isn't specified, SQL Server populates the index.

If CHANGE_TRACKING is enabled and WITH NO POPULATION is specified, SQL Server returns an error. If CHANGE_TRACKING is enabled and WITH NO POPULATION isn't specified, SQL Server performs a full population on the index.

> **Note**
> For more information, see [Interactions of Change Tracking and NO POPULATION Parameter](#change-tracking-no-population).

#### {ADD | DROP } STATISTICAL_SEMANTICS

**Applies to**: SQL Server 2012 (11.x) and later versions.

Enables or disables statistical semantic indexing for the specified columns. For more information, see [Semantic Search (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/search/semantic-search-sql-server).

#### START { FULL | INCREMENTAL | UPDATE } POPULATION

Tells SQL Server to begin population of the full-text index of *table_name*. If a full-text index population is already in progress, SQL Server returns a warning and doesn't start a new population.

- FULL

  Specifies that every row of the table is retrieved for full-text indexing even if the rows have already been indexed.

- INCREMENTAL

  Specifies that only the modified rows since the last population is retrieved for full-text indexing. INCREMENTAL can be applied only if the table has a column of the type **timestamp**. If a table in the full-text catalog doesn't contain a column of the type **timestamp**, the table undergoes a FULL population.

- UPDATE

  Specifies the processing of all insertions, updates, or deletions since the last time the change-tracking index was updated. Change-tracking population must be enabled on a table, but the background update index or the auto change tracking shouldn't be turned on.

#### {STOP | PAUSE | RESUME } POPULATION

Stops, or pauses any population in progress; or stops or resumes any paused population.

STOP POPULATION doesn't stop auto change tracking or background update index. To stop change tracking, use SET CHANGE_TRACKING OFF.

PAUSE POPULATION and RESUME POPULATION can only be used for full populations. They aren't relevant to other population types because the other populations resume crawls from where the crawl stopped.

#### SET STOPLIST { OFF | SYSTEM | *stoplist_name* }

Changes the full-text stoplist that is associated with the index, if any.

- OFF

  Specifies that no stoplist is associated with the full-text index.

- SYSTEM

  Specifies that the default full-text system STOPLIST should be used for this full-text index.

- *stoplist_name*

  Specifies the name of the stoplist to be associated with the full-text index.

For more information, see [Configure and Manage Stopwords and Stoplists for Full-Text Search](https://learn.microsoft.com/en-us/sql/relational-databases/search/configure-and-manage-stopwords-and-stoplists-for-full-text-search).

#### SET SEARCH PROPERTY LIST { OFF | *property_list_name* } [ WITH NO POPULATION ]

**Applies to**: SQL Server 2012 (11.x) and later versions.

Changes the search property list that is associated with the index, if any.

- OFF

  Specifies that no property list is associated with the full-text index. When you turn off the search property list of a full-text index (`ALTER FULLTEXT INDEX ... SET SEARCH PROPERTY LIST OFF`), property searching on the base table is no longer possible.

  By default, when you turn off an existing search property list, the full-text index automatically repopulates. If you specify WITH NO POPULATION when you turn off the search property list, automatic repopulation doesn't occur. However, we recommend that you eventually run a full population on this full-text index at your convenience. Repopulating the full-text index removes the property-specific metadata of each dropped search property, making the full-text index smaller and more efficient.

- *property_list_name*

  Specifies the name of the search property list to be associated with the full-text index.

  Adding a search property list to a full-text index requires repopulating the index to index the search properties that are registered for the associated search property list. If you specify WITH NO POPULATION when adding the search property list, you need to run a population on the index, at an appropriate time.

> **Important**
> If the full-text index was previously associated with a different search it must be rebuilt property list in order to bring the index into a consistent state. The index is truncated immediately and is empty until the full population runs. For more information, see [Changing the Search Property List Causes Rebuilding the Index](#change-search-property-rebuild-index).

> **Note**
> You can associate a given search property list with more than one full-text index in the same database.

**Find the search property lists on the current database**

- [sys.registered_search_property_lists](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-registered-search-property-lists-transact-sql)

For more information about search property lists, see [Search Document Properties with Search Property Lists](https://learn.microsoft.com/en-us/sql/relational-databases/search/search-document-properties-with-search-property-lists).
