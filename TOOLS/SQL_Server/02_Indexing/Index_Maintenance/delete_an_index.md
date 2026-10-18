---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/delete_an_index"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/delete-an-index"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delete an index

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/delete-an-index)

<!-- explainer:start -->
> **From Microsoft Learn** - Delete an index
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/delete-an-index](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/delete-an-index); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  This topic describes how to delete (drop) an index in SQL Server by using SQL Server Management Studio or Transact-SQL.  

<a id="BeforeYouBegin"></a>

##  <a name="Restrictions"></a> Limitations and Restrictions  
 Indexes created as the result of a PRIMARY KEY or UNIQUE constraint cannot be deleted by using this method. Instead, the constraint must be deleted. To remove the constraint and corresponding index, use [ALTER TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql) with the DROP CONSTRAINT clause in Transact-SQL. For more information, see [Delete Primary Keys](https://learn.microsoft.com/en-us/sql/relational-databases/tables/delete-primary-keys).  
  
  
<a id="Security"></a>
<a id="Permissions"></a>

## Permissions

Requires ALTER permission on the table or view. This permission is granted by default to the **sysadmin** fixed server role and the **db_ddladmin** and **db_owner** fixed database roles.  
  
##  <a name="SSMSProcedure"></a> Using SQL Server Management Studio  
  
#### To delete an index by using Object Explorer  
  
1.  In Object Explorer, expand the database that contains the table on which you want to delete an index.  
  
2.  Expand the **Tables** folder.  
  
3.  Expand the table that contains the index you want to delete.  
  
4.  Expand the **Indexes** folder.  
  
5.  Right-click the index you want to delete and select **Delete**.  
  
6.  In the **Delete Object** dialog box, verify that the correct index is in the **Object to be deleted** grid and click **OK**.  
  
#### To delete an index using Table Designer  
  
1.  In Object Explorer, expand the database that contains the table on which you want to delete an index.  
  
2.  Expand the **Tables** folder.  
  
3.  Right-click the table that contains the index you want to delete and click Design.  
  
4.  On the **Table Designer** menu, click **Indexes/Keys**.  
  
5.  In the **Indexes/Keys** dialog box, select the index you want to delete.  
  
6.  Click **Delete**.  
  
7.  Click **Close**.  
  
8.  On the **File** menu, select **Save**_table_name_.  
  
##  <a name="TsqlProcedure"></a> Using Transact-SQL  
  
#### To delete an index  
  
1.  In **Object Explorer**, connect to an instance of Database Engine.  
  
2.  On the Standard bar, click **New Query**.  
  
3.  Copy and paste the following example into the query window and click **Execute**.  
  
    ```  
    USE AdventureWorks2022;  
    GO  
    -- delete the IX_ProductVendor_BusinessEntityID index  
    -- from the Purchasing.ProductVendor table  
    DROP INDEX IX_ProductVendor_BusinessEntityID   
        ON Purchasing.ProductVendor;  
    GO  
    ```  
  
 For more information, see [DROP INDEX &#40;Transact-SQL&#41;](<../Index_DDL_Reference/drop_index_transact_sql/_index.md>).
