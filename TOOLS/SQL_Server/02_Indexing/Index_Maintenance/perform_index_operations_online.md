---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/perform_index_operations_online"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/perform-index-operations-online"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Perform index operations online

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/perform-index-operations-online)

<!-- explainer:start -->
> **From Microsoft Learn** - Create, rebuild, or drop indexes online in the SQL Server Database Engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/perform-index-operations-online](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/perform-index-operations-online); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article describes how to create, rebuild, or drop indexes online using SQL Server Management Studio or Transact-SQL. The `ONLINE` option allows concurrent user access to the underlying table or clustered index data and any associated nonclustered indexes during these index operations. For example, while a clustered index is being rebuilt by one user, that user and others can continue to update and query the underlying data.

When you perform data definition language (DDL) operations offline, such as building or rebuilding a clustered index, these operations hold exclusive (`X`) locks on the underlying data and associated indexes. This prevents modifications and queries to the underlying data until the index operation is complete.

> **Note**
> Index rebuild commands might hold exclusive locks on clustered indexes after a large object column is dropped from a table, even when performed online.

The `ONLINE` option is available in the following Transact-SQL statements.

- [CREATE INDEX](<../Index_DDL_Reference/create_index_transact_sql/_index.md>)
- [ALTER INDEX](<../Index_DDL_Reference/alter_index_transact_sql/_index.md>)
- [DROP INDEX](<../Index_DDL_Reference/drop_index_transact_sql/_index.md>)
- [ALTER TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql) (To add or drop `UNIQUE` or `PRIMARY KEY` constraints)

For limitations and restrictions concerning creating, rebuilding, or dropping indexes online, see [Guidelines for online index operations](<guidelines_for_online_index_operations/_index.md>).

To use resumable index operations, an index operation must be performed online. For more information, see [Resumable index considerations](<guidelines_for_online_index_operations/04_Resumable_index_considerations.md#resumable-index-considerations>).

## Supported platforms

Online index operations aren't available in every edition of SQL Server. For a list of features supported by the editions in SQL Server, see [Editions and supported features of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025).

Online index operations are available in Azure SQL Database and Azure SQL Managed Instance.

## Permissions

Requires the `ALTER` permission on the table or view.

## <a id="SSMSProcedure"></a> Use SQL Server Management Studio

1. In Object Explorer, expand the database that contains the table on which you want to rebuild an index online.

1. Expand the **Tables** folder.

1. Expand the table on which you want to rebuild an index online.

1. Expand the **Indexes** folder.

1. Use the context menu for the index that you want to rebuild online and select **Properties**.

1. Under **Select a page**, select **Options**.

1. Select **Allow online DML processing**, and then select **True** from the list.

1. Select **OK**.

1. Use the context menu for the index that you want to rebuild online and select **Rebuild**.

1. In the **Rebuild Indexes** dialog box, verify that the correct index is in the **Indexes to rebuild** grid and select **OK**.

## <a id="TsqlProcedure"></a> Use Transact-SQL

The following example rebuilds an existing online index in the `AdventureWorks` sample database.

```sql
ALTER INDEX AK_Employee_NationalIDNumber
    ON HumanResources.Employee
    REBUILD WITH (ONLINE = ON);
```

The following example deletes a clustered index online and moves the resulting table (heap) to the filegroup `NewGroup` by using the `MOVE TO` clause. The `sys.indexes`, `sys.tables`, and `sys.filegroups` catalog views are queried to verify the index and table placement in the filegroups before and after the move.

For more information, see [ALTER INDEX (Transact-SQL)](<../Index_DDL_Reference/alter_index_transact_sql/_index.md>).

## Related content

- [Guidelines for online index operations](<guidelines_for_online_index_operations/_index.md>)
- [How online index operations work](<how_online_index_operations_work/_index.md>)
