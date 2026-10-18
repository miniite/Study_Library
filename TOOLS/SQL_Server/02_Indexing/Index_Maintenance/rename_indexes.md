---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/rename_indexes"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/rename-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Rename Indexes

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/rename-indexes)

<!-- explainer:start -->
> **From Microsoft Learn** - Rename Indexes
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/rename-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/rename-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  This topic describes how to rename an index in SQL Server by using SQL Server Management Studio or Transact-SQL. Renaming an index replaces the current index name with the new name that you provide. The specified name must be unique within the table or view. For example, two tables can have an index named **XPK_1**, but the same table cannot have two indexes named **XPK_1**. You cannot create an index with the same name as an existing disabled index. Renaming an index does not cause the index to be rebuilt.  

<a id="BeforeYouBegin"></a>

##  <a name="Restrictions"></a> Limitations and Restrictions  
 When you create a PRIMARY KEY or UNIQUE constraint on a table, an index with the same name as the constraint is automatically created for the table. Because index names must be unique within the table, you cannot create or rename an index to have the same name as an existing PRIMARY KEY or UNIQUE constraint on the table.  
  
  
<a id="Security"></a>
<a id="Permissions"></a>

## Permissions

Requires ALTER permission on the index.  
  
##  <a name="SSMSProcedure"></a> Using SQL Server Management Studio  
  
#### To rename an index by using the Table Designer  
  
1.  In Object Explorer, click the plus sign to expand the database that contains the table on which you want to rename an index.  
  
2.  Click the plus sign to expand the **Tables** folder.  
  
3.  Right-click the table on which you want to rename an index and select **Design**.  
  
4.  On the **Table Designer** menu, click **Indexes/Keys**.  
  
5.  Select the index you want to rename in the **Selected Primary/Unique Key or Index** text box.  
  
6.  In the grid, click **Name** and type a new name into the text box.  
  
7.  Click **Close**.  
  
8.  On the **File** menu, click **Save**_table_name_.  

#### To rename an index by using Object Explorer  
  
1.  In Object Explorer, click the plus sign to expand the database that contains the table on which you want to rename an index.  
  
2.  Click the plus sign to expand the **Tables** folder.  
  
3.  Click the plus sign to expand the table on which you want to rename an index.  
  
4.  Click the plus sign to expand the **Indexes** folder.  
  
5.  Right-click the index you want to rename and select **Rename**.  
  
6.  Type the index's new name and press Enter.  
  
##  <a name="TsqlProcedure"></a> Using Transact-SQL  
  
#### To rename an index  
  
1.  In **Object Explorer**, connect to an instance of Database Engine.  
  
2.  On the Standard bar, click **New Query**.  
  
3.  Copy and paste the following example into the query window and click **Execute**.  
  
    ```  
    USE AdventureWorks2022;  
    GO  
    --Renames the IX_ProductVendor_VendorID index on the Purchasing.ProductVendor table to IX_VendorID.   
  
    EXEC sp_rename N'Purchasing.ProductVendor.IX_ProductVendor_VendorID', N'IX_VendorID', N'INDEX';   
    GO  
    ```  
  
 For more information, see  [sp_rename &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-rename-transact-sql).
