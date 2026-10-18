---
id: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor/columnstore_index_recommendations_in_database"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/columnstore-index-recommendations-in-database-engine-tuning-advisor-dta"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Columnstore index recommendations in Database Engine Tuning Advisor (DTA)

**Learn page** · `best-practice` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/columnstore-index-recommendations-in-database-engine-tuning-advisor-dta)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how the Database Engine Tuning Advisor can analyze your workload and recommend rowstore and columnstore indexes to build on the database in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/columnstore-index-recommendations-in-database-engine-tuning-advisor-dta](https://learn.microsoft.com/en-us/sql/relational-databases/performance/columnstore-index-recommendations-in-database-engine-tuning-advisor-dta); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

 
  Data warehousing and analytic workloads can greatly benefit from [columnstore indexes](<../../02_Indexing/Columnstore/Columnstore_Architecture/create_columnstore_index_transact_sql/_index.md>) as well as traditional rowstore indexes. The choice of which rowstore and columnstore indexes to build for your database is dependent on your application's workload. In SQL Server 2016, the [Database Engine Tuning Advisor (DTA)](<database_engine_tuning_advisor/_index.md>) can analyze your workload and recommend an appropriate combination of rowstore and columnstore indexes to build on the database. 
  
 This feature is available with SQL Server Management Studio version **16.4** or higher. 
  
## How to enable columnstore index recommendations in Database Engine Tuning Advisor GUI

  
  1. Launch Database Engine Tuning Advisor and open a new tuning session.
  
  2. Select database(s) and workload for tuning in the **General** pane.
  
  3. In the Tuning Options pane select the checkbox **Recommend columnstore indexes** (see figure below).
  ![DTA Columnstore indexes Tuning Option](<../../_media/dta_columnstore_indexes_tuning_option_b23985.gif>)
 
  4. Select other tuning options and click on **Start Analysis** button.
  
  5. Once tuning is complete,  view all recommendations including any columnstore indexes in the **Recommendations** pane (see figure below).      
  ![DTA columnstore index recommendation](<../../_media/dta_columnstore_index_recommendation_a82fc1.gif>)
  
  6. Select the **Definition** hyperlink to view the SQL Data Definition Language (DDL) statement that can create the recommended index. By default, DTA uses the suffix **col** in the name of columnstore indexes to make it easier to identify columnstore indexes (see figure below).
  ![DTA columnstore index definition](<../../_media/dta_columnstore_index_definition_9cef48.gif>) 
  
  
  ## How to enable columnstore index recommendations in dta.exe Utility

To  enable columnstore recommendations when using dta.exe command line utility, use the **-fc** command line parameter.

For more information on dta.exe command line utility, see [dta Utility](https://learn.microsoft.com/en-us/sql/tools/dta/dta-utility)

## Related content

- [Columnstore indexes: overview](<../../02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_overview/_index.md>)
- [Database Engine Tuning Advisor](<database_engine_tuning_advisor/_index.md>)
- [Tutorial: Database Engine Tuning Advisor](https://learn.microsoft.com/en-us/sql/tools/dta/tutorial-database-engine-tuning-advisor)
