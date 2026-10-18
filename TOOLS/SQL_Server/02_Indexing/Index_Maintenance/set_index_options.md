---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/set_index_options"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/set-index-options"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set Index Options

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/set-index-options)

<!-- explainer:start -->
> **From Microsoft Learn** - Set Index Options
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/set-index-options](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/set-index-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) 

This topic describes how to modify the properties of an index in SQL Server by using SQL Server Management Studio or Transact-SQL.

<a id="BeforeYouBegin"></a>

## <a name="Restrictions"></a> Limitations and Restrictions

- The following options are immediately applied to the index by using the SET clause in the ALTER INDEX statement: ALLOW_PAGE_LOCKS, ALLOW_ROW_LOCKS, OPTIMIZE_FOR_SEQUENTIAL_KEY, IGNORE_DUP_KEY, and STATISTICS_NORECOMPUTE.
- The following options can be set when you rebuild an index by using either ALTER INDEX REBUILD or CREATE INDEX WITH DROP_EXISTING: PAD_INDEX, FILLFACTOR, SORT_IN_TEMPDB, IGNORE_DUP_KEY, STATISTICS_NORECOMPUTE, ONLINE, ALLOW_ROW_LOCKS, ALLOW_PAGE_LOCKS, MAXDOP, and DROP_EXISTING (CREATE INDEX only).

<a id="Security"></a>
<a id="Permissions"></a>

## Permissions

Requires ALTER permission on the table or view.

## <a name="SSMSProcedure"></a> Using SQL Server Management Studio

### To modify the properties of an index in Table Designer

1. In Object Explorer, click the plus sign to expand the database that contains the table on which you want to modify an index's properties.
2. Click the plus sign to expand the **Tables** folder.
3. Right-click the table on which you want to modify an index's properties and select **Design**.
4. On the **Table Designer** menu, click **Indexes/Keys**.
5. Select the index that you want to modify. Its properties will show up in the main grid.
6. Change the settings of any and all properties to customize the index.
7. Click **Close**.
8. On the **File** menu, select **Save**_table_name_.

### To modify the properties of an index in Object Explorer

1. In Object Explorer, click the plus sign to expand the database that contains the table on which you want to modify an index's properties.
2. Click the plus sign to expand the **Tables** folder.
3. Click the plus sign to expand the table on which you want to modify an index's properties.
4. Click the plus sign to expand the **Indexes** folder.
5. Right-click the index of which you want to modify the properties and select **Properties**.
6. Under **Select a page**, select **Options**.
7. Change the settings of any and all properties to customize the index.
8. To add, remove, or change the position of an index column, select the **General** page from the **Index Properties -** _index_name_ dialog box. For more information, see [Index Properties F1 Help](<../Index_Design_Methodology/index_properties_f1_help/_index.md>)

## <a name="TsqlProcedure"></a> Using Transact-SQL

### To see the properties of all the indexes in a table

The following example shows the properties of all indexes in a table in the AdventureWorks database.

```sql
SELECT i.name AS index_name
   , i.type_desc
   , i.is_unique
   , ds.type_desc AS filegroup_or_partition_scheme
   , ds.name AS filegroup_or_partition_scheme_name
   , i.ignore_dup_key
   , i.is_primary_key
   , i.is_unique_constraint
   , i.fill_factor
   , i.is_padded
   , i.is_disabled
   , i.allow_row_locks
   , i.allow_page_locks
   , i.has_filter
   , i.filter_definition
FROM sys.indexes AS i
   INNER JOIN sys.data_spaces AS ds
      ON i.data_space_id = ds.data_space_id
   WHERE is_hypothetical = 0 AND i.index_id <> 0
       AND i.object_id = OBJECT_ID('HumanResources.Employee')
;
```

#### To set the properties of an index

The following examples set the properties of indexes in the AdventureWorks database.

For more information, see [ALTER INDEX &#40;Transact-SQL&#41;](<../Index_DDL_Reference/alter_index_transact_sql/_index.md>).
