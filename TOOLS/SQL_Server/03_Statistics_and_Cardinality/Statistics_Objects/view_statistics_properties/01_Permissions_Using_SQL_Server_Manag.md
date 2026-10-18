---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects/view_statistics_properties/01_Permissions_Using_SQL_Server_Manag"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/statistics/view-statistics-properties"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View Statistics Properties - Permissions + Using SQL Server Management Studio

[← overview](<_index.md>) · [Using Transact-SQL →](<02_Using_Transact_SQL.md>) · section 1/2 of [View Statistics Properties](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn how to display current query optimization statistics for a table or indexed view in SQL Server by using SQL Server Management Studio or Transact-SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/statistics/view-statistics-properties](https://learn.microsoft.com/en-us/sql/relational-databases/statistics/view-statistics-properties); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Permissions

In order to view the statistics object, the user must own the table or the user must be a member of the **sysadmin** fixed server role, the **db_owner** fixed database role, or the **db_ddladmin** fixed database role.  

In Fabric Data Warehouse and the SQL analytics endpoint, you must have `SELECT` permission on the table or be a member of the Viewer workspace role or a higher role.

#### To view statistics properties  
  
1.  In **Object Explorer**, click the plus sign to expand the database in which you want to create a new statistic.  
  
2.  Click the plus sign to expand the **Tables** folder.  
  
3.  Click the plus sign to expand the table in which you want to view the statistic's properties.  
  
4.  Click the plus sign to expand the **Statistics** folder.  
  
5.  Right-click the Statistics object of which you want to view the properties and select **Properties**.  
  
6.  In the **Statistics Properties -** _statistics_name_ dialog box, in the **Select a page** pane, select **Details**.  
  
     The following properties show on the **Details** page in the **Statistics Properties -** _statistics_name_ dialog box.  
  
     **Table Name**  
     Displays the name of the table described by the statistics.  
  
     **Statistics Name**  
     Displays the name of the database object where the statistics are stored.  
  
     **Statistics for INDEXstatistics_name**  
     This text box shows the properties returned from the statistics object. This properties are divided into three sections: Stats Header, Density Vector, and Histogram.  
  
     The following information describes the columns returned in the result set for the Stats Header.  
  
     **Name**  
     Name of the statistics object.  
  
     **Updated**  
     Date and time the statistics were last updated.  
  
     **Rows**  
     Total number of rows in the table or indexed view when the statistics were last updated. If the statistics are filtered or correspond to a filtered index, the number of rows might be less than the number of rows in the table.  
  
     **Rows Sampled**  
     Total number of rows sampled for statistics calculations. If Rows Sampled < Rows, the displayed histogram and density results are estimates based on the sampled rows.  
  
     **Steps**  
     Number of steps in the histogram. Each step spans a range of column values followed by an upper bound column value. The histogram steps are defined on the first key column in the statistics. The maximum number of steps is 200.  
  
     **Density**  
     Calculated as 1 / *distinct values* for all values in the first key column of the statistics object, excluding the histogram boundary values. This Density value is not used by the query optimizer and is displayed for backward compatibility with versions before SQL Server 2008.  
  
     **Average Key Length**  
     Average number of bytes per value for all of the key columns in the statistics object.  
  
     **String Index**  
     Yes indicates the statistics object contains string summary statistics to improve the cardinality estimates for query predicates that use the LIKE operator; for example, `WHERE ProductName LIKE '%Bike'`. String summary statistics are stored separately from the histogram and are created on the first key column of the statistics object when it is of type **char**, **varchar**, **nchar**, **nvarchar**, **varchar(max)**, **nvarchar(max)**, **text**, or **ntext**, with the exception of **char** and **varchar** columns using a UTF-8 collation.
  
     **Filter Expression**  
     Predicate for the subset of table rows included in the statistics object. NULL = non-filtered statistics.  
  
     **Unfiltered Rows**  
     Total number of rows in the table before applying the filter expression. If Filter Expression is NULL, Unfiltered Rows is equal to Rows.  
  
     The following information describes the columns returned in the result set for the Density Vector.  
  
     **All Density**  
     Density is 1 / *distinct values*. Results display density for each prefix of columns in the statistics object, one row per density. A distinct value is a distinct list of the column values per row and per columns prefix. For example, if the statistics object contains key columns (A, B, C), the results report the density of the distinct lists of values in each of these column prefixes: (A), (A,B), and (A, B, C). Using the prefix (A, B, C), each of these lists is a distinct value list: (3, 5, 6), (4, 4, 6), (4, 5, 6), (4, 5, 7). Using the prefix (A, B) the same column values have these distinct value lists: (3, 5), (4, 4), and (4, 5).  
  
     **Average Length**  
     Average length, in bytes, to store a list of the column values for the column prefix. For example, if the values in the list (3, 5, 6) each require 4 bytes the length is 12 bytes.  
  
     **Columns**  
     Names of columns in the prefix for which All density and Average length are displayed.  
  
     The following information describes the columns returned in the result set for the Histogram.  
  
     **RANGE_HI_KEY**  
     Upper bound column value for a histogram step. The column value is also called a key value.  
  
     **RANGE_ROWS**  
     Estimated number of rows whose column value falls within a histogram step, excluding the upper bound.  
  
     **EQ_ROWS**  
     Estimated number of rows whose column value equals the upper bound of the histogram step.  
  
     **DISTINCT_RANGE_ROWS**  
     Estimated number of rows with a distinct column value within a histogram step, excluding the upper bound.  
  
     **AVG_RANGE_ROWS**  
     Average number of rows with duplicate column values within a histogram step, excluding the upper bound (RANGE_ROWS / DISTINCT_RANGE_ROWS for DISTINCT_RANGE_ROWS > 0).  
  
7.  Click **OK**.
