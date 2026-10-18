---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Batch_Mode_Execution/columnstore_indexes_query_performance/02_Columnstore_performance_explained"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Batch_Mode_Execution"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-query-performance"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Columnstore indexes - query performance - Columnstore performance explained

[← Recommendations for improving query performance](<01_Recommendations_for_improving_quer.md>) · [Segment elimination →](<03_Segment_elimination.md>) · section 2/4 of [Columnstore indexes - query performance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Columnstore index query performance recommendations for achieving the fast query performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-query-performance](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-query-performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Columnstore indexes achieve high query performance by combining high-speed in-memory batch mode processing with techniques that greatly reduce I/O requirements. Since analytics queries scan large numbers of rows, they are typically I/O-bound, and therefore reducing I/O during query execution is critical to the design of columnstore indexes. Once data is read into memory, it is critical to reduce the number of in-memory operations.

Columnstore indexes reduce I/O and optimize in-memory operations through high data compression, columnstore elimination, rowgroup elimination, and batch processing.

### Data compression

Columnstore indexes achieve up to 10 times greater data compression than rowstore indexes. This greatly reduces the I/O required to execute analytics queries and therefore improves query performance.

- Columnstore indexes read compressed data from disk, which means fewer bytes of data need to be read into memory.

- Columnstore indexes store data in compressed form in memory, reducing I/O by avoiding reading the same data into memory. For example, with 10 times compression, columnstore indexes can keep 10 times more data in memory, compared to storing the data in uncompressed form. With more data in memory, it is more likely that the columnstore index finds the data it needs in memory without incurring unnecessary reads from disk.

- Columnstore indexes compress data by columns instead of by rows, achieving high compression rates and reducing the size of the data stored on disk. Each column is compressed and stored independently. Data within a column always has the same data type, and tends to have similar values. Columnstore data compression techniques are great at achieving higher compression rates when values are similar.

For example, a fact table stores customer addresses and has a column for `country-region`. The total number of possible values is fewer than 200. Some of those values are repeated many times. If the fact table has 100 million rows, the `country-region` column compresses easily and requires little storage. Row-by-row compression isn't able to capitalize on the similarity of column values in this way, and must use more bytes to compress the values in the `country-region` column.

### Column elimination

Columnstore indexes skip reading in columns that aren't referenced by the query. Column elimination further reduces I/O for query execution and therefore improves query performance.

- Column elimination is possible because the data is organized and compressed column by column. In contrast, when data is stored row-by-row, the column values in each row are physically stored together and can't be easily separated. The Query Processor needs to read in an entire row to retrieve specific column values, increasing I/O because extra data is unnecessarily read into memory.

For example, if a table has 50 columns and the query only uses five of those columns, the columnstore index only fetches the five columns from disk. It skips reading in the other 45 columns, reducing I/O by another 90%, assuming all columns are of similar size. If the same data are stored in a rowstore, the query processor needs to read the remaining 45 columns.

### Rowgroup elimination

For full table scans, a large percentage of the data usually doesn't match the query predicate criteria. By using metadata, the columnstore index is able to skip reading in the rowgroups that don't contain data required for the query result, all without actual I/O. This ability, called rowgroup elimination, reduces I/O for full table scans and therefore improves query performance.

**When does a columnstore index need to perform a full table scan?**

Starting with SQL Server 2016 (13.x), you can create one or more regular nonclustered rowstore, or B-tree, indexes on a clustered columnstore index. The nonclustered B-tree indexes can speed up a query that has an equality predicate or a predicate with a small range of values. For more complicated predicates, the query optimizer might choose a full table scan. Without the ability to skip rowgroups, a full table scan can be time-consuming, especially for large tables.

**When does an analytics query benefit from rowgroup elimination for a full-table scan?**

For example, a retail business models their sales data using a fact table with clustered columnstore index. Each new sale stores various attributes of the transaction, including the date a product is sold. Interestingly, even though columnstore indexes don't guarantee a sorted order, rows in this table are loaded in a date-sorted order. Over time this table grows. Although the retail business might keep sales data for the last 10 years, an analytics query might only need to compute an aggregate for last quarter. Columnstore indexes can eliminate accessing the data for the previous 39 quarters by just looking at the metadata for the date column. This is a 97% reduction in the amount of data that is read into memory and processed.

**Which rowgroups are skipped in a full table scan?**

To determine which rows groups to eliminate, the columnstore index uses metadata to store the minimum and maximum values of each column segment for each rowgroup. When none of the column segment ranges meet the query predicate criteria, the entire rowgroup is skipped without doing any actual I/O. This works because the data is usually loaded in a sorted order. Although row sorting isn't guaranteed, similar data values are often located within the same rowgroup or a neighboring rowgroup.

For more information about rowgroups, see [Columnstore index design guidelines](<../../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>).

### Batch mode execution

[Batch mode execution](<../../../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/01_Execution_modes.md#batch-mode-execution>) processes rows in groups, usually up to 900 at a time, to improve efficiency. For example, the query `SELECT SUM(Sales) FROM SalesData` calculates the total sales from the `SalesData` table. In batch mode, the query engine processes the data in groups of 900 rows. This approach reduces the metadata access cost and other types of overhead by spreading them across all rows in a batch, rather than incurring the overhead for each row. Additionally, batch mode works with compressed data when possible and removes some of the exchange operators used in row mode, significantly speeding up analytical queries.

Not all query execution operators can be executed in batch mode. For example, data manipulation language (DML) operations such as insert, delete, or update are executed one row at a time. Batch mode operator such as Scan, Join, Aggregate, Sort, and others can improve query performance. Since the columnstore index was introduced in SQL Server 2012 (11.x), there is a sustained effort to expand the operators that can be executed in the batch mode. The following table shows the operators that run in batch mode according to the product version.

|Batch Mode Operators|When used|SQL Server 2012 (11.x)|SQL Server 2014 (12.x)|SQL Server 2016 (13.x) and SQL Database<sup>1</sup>|Comments|
|---------------------------|------------------------|---------------------|---------------------|---------------------------------------|--------------|
|DML operations (insert, delete, update, merge)||no|no|no|Performance gains from using batch mode with DML aren't significant.|
|columnstore index scan|SCAN|Not available|yes|yes|For columnstore indexes, we can push the predicate to the SCAN node.|
|columnstore index Scan (nonclustered)|SCAN|yes|yes|yes|yes|
|index seek||Not available|Not available|no|We perform a seek operation through a nonclustered B-tree index in row mode.|
|compute scalar|Expression that evaluates to a scalar value.|yes|yes|yes|Like all batch mode operators, there are some restrictions on data type.|
|concatenation|UNION and UNION ALL|no|yes|yes||
|filter|Applying predicates|yes|yes|yes||
|hash match|Hash-based aggregate functions, outer hash join, right hash join, left hash join, right inner join, left inner join|yes|yes|yes|Restrictions for aggregation: no min/max for strings. Aggregation functions available are sum/count/avg/min/max.<br />Restrictions for join: no mismatched type joins on non-integer types.|
|merge join||no|no|no||
|multi-threaded queries||yes|yes|yes||
|nested loops||no|no|no||
|single-threaded queries running under MAXDOP 1||no|no|yes||
|single-threaded queries with a serial query plan||no|no|yes||
|sort|Order by clause on SCAN with columnstore index.|no|no|yes||
|top sort||no|no|yes||
|window aggregates||Not available|Not available|yes|New operator in SQL Server 2016 (13.x).|

<sup>1</sup> Applies to SQL Server 2016 (13.x), SQL Database Premium tiers, Standard tiers - S3 and higher, and all vCore tiers, and Azure Synapse Analytics.

For more information, see the [Query Processing Architecture Guide](<../../../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/01_Execution_modes.md#batch-mode-execution>).

### Aggregate pushdown

 A normal execution path for aggregate computation to fetch the qualifying rows from the SCAN node and aggregate the values in Batch Mode. While this delivers good performance, starting with SQL Server 2016 (13.x), the aggregate operation can be pushed to the SCAN node. Aggregate pushdown improves the performance of aggregate computations by orders of magnitude on top of Batch Mode execution, provided the following conditions are met:

- The aggregates are `MIN`, `MAX`, `SUM`, `COUNT` and `COUNT(*)`. 
- Aggregate operator must be on top of SCAN node or SCAN node with `GROUP BY`.
- This aggregate isn't a distinct aggregate.
- The aggregate column isn't a string column.
- The aggregate column isn't a virtual column. 
- The input and output data type must be one of the following and must fit within 64 bits:
    - **tinyint**, **int**, **bigint**, **smallint**, **bit**
    - **smallmoney**, **money**, **decimal** and **numeric** with precision <= 18
    - **smalldate**, **date**, **datetime**, **datetime2**, **time**

For example, aggregate pushdown is done in both of the following queries:

```sql
SELECT  productkey, SUM(TotalProductCost)
FROM FactResellerSalesXL_CCI
GROUP BY productkey;
    
SELECT  SUM(TotalProductCost)
FROM FactResellerSalesXL_CCI;
```

### String predicate pushdown

When designing a data warehouse schema, the recommended schema modeling is to use star-schema or snowflake schema consisting of one or more fact tables and many dimension tables. 

> **Tip**
> The [fact table](https://wikipedia.org/wiki/Fact_table) stores the business measurements or transactions and [dimension table](https://wikipedia.org/wiki/Dimension_table) store the dimensions across which facts need to be analyzed. For more information on dimensional modeling, see [Dimensional modeling in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-warehouse/dimensional-modeling-overview).

For example, a fact can be a record representing a sale of a particular product in a specific region while the dimension represents a set of regions, products and so on. The fact and dimension tables are connected through a primary/foreign key relationship. Most commonly used analytics queries join one or more dimension tables with the fact table.

Let us consider a dimension table `Products`. A typical primary key is `ProductCode`, commonly represented as string. For performance of queries, it is a best practice to create surrogate key, typically an **integer** column, to refer to the row in the dimension table from the fact table.

The columnstore index runs analytics queries with joins and predicates involving numeric or integer-based keys efficiently. SQL Server 2016 (13.x) improved the performance of analytics queries with string-based columns significantly, by pushing down the predicates with string columns to the SCAN node.

String predicate pushdown leverages the primary/secondary dictionary created for columns to improve the query performance. For example, consider a string column segment within a rowgroup consisting of 100 distinct string values. Each distinct string value is referenced 10,000 times on average, assuming one million rows. With string predicate pushdown, the query execution computes the predicate against the values in the dictionary. If the predicate qualifies, all rows referring to the dictionary value are automatically qualified. This improves the performance in two ways:

- Only the qualified row is returned reducing number of the rows that need to flow out of scan node.
- The number of string comparisons are reduced. In this example, only 100 string comparisons are required as against 1 million comparisons. There are some limitations:
    -   No string predicate pushdown for delta rowgroups. There is no dictionary for columns in delta rowgroups.
    -   No string predicate pushdown if dictionary exceeds 64-KB entries.
    -   Expression evaluating nulls aren't supported.
