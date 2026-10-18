---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Maintenance/delete_statistics"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/statistics/delete-statistics"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delete Statistics

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/statistics/delete-statistics)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to delete, or drop, statistics from tables and views in SQL Server by using SQL Server Management Studio or Transact-SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/statistics/delete-statistics](https://learn.microsoft.com/en-us/sql/relational-databases/statistics/delete-statistics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  You can delete (drop) statistics from tables and views in SQL Server by using SQL Server Management Studio or Transact-SQL  

<a id="BeforeYouBegin"></a>

##  <a name="Restrictions"></a> Limitations and Restrictions
  
-   Be careful when you drop statistics. Doing so may affect the execution plan chosen by the query optimizer.  
  
-   Statistics on indexes cannot be dropped by using DROP STATISTICS. Statistics remain as long as the index exists.  

-   In Fabric Data Warehouse and the SQL analytics endpoint, `DROP STATISTICS` supports one single-column histogram statistics object per statement. For more information, see [Statistics in Fabric Data Warehouse](https://learn.microsoft.com/en-us/fabric/data-warehouse/statistics).
  
  
<a id="Security"></a>
<a id="Permissions"></a>

## Permissions

Requires ALTER permission on the table or view.  
  
##  <a name="SSMSProcedure"></a> Using SQL Server Management Studio  
  
#### To drop statistics from a table or view  
  
1.  In **Object Explorer**, click the plus sign to expand the database in which you want to delete a statistic.  
  
2.  Click the plus sign to expand the **Tables** folder.  
  
3.  Click the plus sign to expand the table in which you want to delete a statistic.  
  
4.  Click the plus sign to expand the **Statistics** folder.  
  
5.  Right-click the statistics object that you want to delete and select **Delete**.  
  
6.  In the **Delete Object** dialog box, ensure that the correct statistic has been selected and click **OK**.  

##  <a name="TsqlProcedure"></a> Using Transact-SQL  
  
#### To drop statistics from a table or view  
  
1.  In **Object Explorer**, connect to an instance of Database Engine.  
  
2.  On the Standard bar, click **New Query**.  
  
3.  Copy and paste the following example into the query window and click **Execute**.  
  
    ```  
    USE AdventureWorks2022;  
    GO  
    -- First, create two statistics named VendorCredit and CustomerTotal  
    -- The first statistic uses a random 50% sample of information provided from the Name and CreditRating columns in the Purchasing.Vendor table.  
    CREATE STATISTICS VendorCredit  
        ON Purchasing.Vendor (Name, CreditRating)  
        WITH SAMPLE 50 PERCENT  
    -- The second statistic uses all of the information from the CustomerID and TotalDue columns in the Sales.SalesOrderHeader table  
    CREATE STATISTICS CustomerTotal  
        ON Sales.SalesOrderHeader (CustomerID, TotalDue)  
        WITH FULLSCAN;  
    GO  
    -- This next statement drops both of the statistics created above. Note that the naming convention is [table_name].[statistics_name].  
    DROP STATISTICS Purchasing.Vendor.VendorCredit, Sales.SalesOrderHeader.CustomerTotal;  
    GO  
    ```  
  
 For more information, see [DROP STATISTICS &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-statistics-transact-sql).
