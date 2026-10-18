---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/alter_fulltext_index_transact_sql/04_Change_the_search_property_list_ca"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-fulltext-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ALTER FULLTEXT INDEX (Transact-SQL) - Change the search property list causes rebuilding the index

[← Interactions of change tracking and NO POPULATION parameter](<03_Interactions_of_change_tracking_an.md>) · [Examples →](<05_Examples.md>) · section 4/5 of [ALTER FULLTEXT INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Changes the properties of a full-text index in SQL Server and Azure SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-fulltext-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-fulltext-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The first time that a full-text index is associated with a search property list, the index must be repopulated to index property-specific search terms. The existing index data isn't truncated.

However, if you associate the full-text index with a different property list, the index is rebuilt. Rebuilding immediately truncates the full-text index, removing all existing data, and the index must be repopulated. While the population progresses, full-text queries on the base table search only on the table rows that have already been indexed by the population. The repopulated index data includes metadata from the registered properties of the newly added search property list.

Scenarios that cause rebuilding include:

- Switch directly to a different search property list (see "Scenario A," later in this section).

- Turn off the search property list, and later associate the index with any search property list (see "Scenario B," later in this section).

> **Note**
> For more information about how full-text search works with search property lists, see [Search Document Properties with Search Property Lists](https://learn.microsoft.com/en-us/sql/relational-databases/search/search-document-properties-with-search-property-lists). For information about full populations, see [Populate Full-Text Indexes](https://learn.microsoft.com/en-us/sql/relational-databases/search/populate-full-text-indexes).

### Scenario A: Switch directly to a different search property list

1. A full-text index is created on `table_1` with a search property list `spl_1`:

   ```sql
   CREATE FULLTEXT INDEX ON table_1 (column_name) KEY INDEX unique_key_index
       WITH SEARCH PROPERTY LIST=spl_1,
       CHANGE_TRACKING OFF, NO POPULATION;
   ```

1. A full population is run on the full-text index:

   ```sql
   ALTER FULLTEXT INDEX ON table_1 START FULL POPULATION;
   ```

1. The full-text index is later associated a different search property list, `spl_2`, using the following statement:

   ```sql
   ALTER FULLTEXT INDEX ON table_1 SET SEARCH PROPERTY LIST spl_2;
   ```

   This statement causes a full population, the default behavior.  However, before beginning this population, the Full-Text Engine automatically truncates the index.

### Scenario B: Turn off the search property list and later associate the index with any search property list

1. A full-text index is created on `table_1` with a search property list `spl_1`, followed by an automatic full population (the default behavior):

   ```sql
   CREATE FULLTEXT INDEX ON table_1 (column_name) KEY INDEX unique_key_index
       WITH SEARCH PROPERTY LIST=spl_1;
   ```

1. The search property list is turned off, as follows:

   ```sql
   ALTER FULLTEXT INDEX ON table_1
       SET SEARCH PROPERTY LIST OFF WITH NO POPULATION;
   ```

1. The full-text index is once more associated either the same search property list or a different one.

   For example, the following statement reassociates the full-text index with the original search property list, `spl_1`:

   ```sql
   ALTER FULLTEXT INDEX ON table_1 SET SEARCH PROPERTY LIST spl_1;
   ```

   This statement starts a full population, the default behavior.

   > **Note**
   > The rebuild would also be required for a different search property list, such as `spl_2`.

## Permissions

The user must have ALTER permission on the table or indexed view, or be a member of the **sysadmin** fixed server role, or the **db_ddladmin** or **db_owner** fixed database roles.

If SET STOPLIST is specified, the user must have REFERENCES permission on the stoplist. If SET SEARCH PROPERTY LIST is specified, the user must have REFERENCES permission on the search property list. The owner of the specified stoplist or search property list can grant REFERENCES permission, if the owner has  ALTER FULLTEXT CATALOG permissions.

> **Note**
> The public is granted REFERENCES permission to the default stoplist that is shipped with SQL Server.
