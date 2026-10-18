---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/09_Nonclustered_index_design_guidelin"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index architecture and design guide - Nonclustered index design guidelines

[← Clustered index design guidelines](<08_Clustered_index_design_guidelines.md>) · [Unique index design guidelines →](<10_Unique_index_design_guidelines.md>) · section 9/16 of [Index architecture and design guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/16)** - Learn about designing efficient indexes in SQL Server and Azure SQL to achieve good database and application performance. Read about index architecture and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The main difference between a clustered and a nonclustered index is that a nonclustered index contains a subset of the columns in the table, usually sorted differently from the clustered index. Optionally, a nonclustered index can be filtered, which means that it contains a subset of all rows in the table.

A disk-based rowstore nonclustered index contains the row locators that point to the storage location of the row in the base table. You can create multiple nonclustered indexes on a table or indexed view. Generally, nonclustered indexes should be designed to improve the performance of frequently used queries that would need to scan the base table otherwise.

Similar to the way you use an index in a book, the query optimizer searches for a data value by searching the nonclustered index to find the location of the data value in the table and then retrieves the data directly from that location. This makes nonclustered indexes the optimal choice for exact match queries because the index contains entries describing the exact location in the table of the data values being searched for in the queries.

For example, to query the `HumanResources.Employee` table for all employees that report to a specific manager, the query optimizer might use the nonclustered index `IX_Employee_ManagerID`; this has `ManagerID` as its first key column. Because the `ManagerID` values are ordered in the nonclustered index, the query optimizer can quickly find all entries in the index that match the specified `ManagerID` value. Each index entry points to the exact page and row in the base table where the corresponding data from all other columns can be retrieved. After the query optimizer finds all entries in the index, it can go directly to the exact page and row to retrieve the data instead of scanning the entire base table.

### Nonclustered index architecture

Disk-based rowstore nonclustered indexes have the same B+ tree structure as clustered indexes, except for the following differences:

- A nonclustered index doesn't necessarily contain all columns and rows of the table.

- The leaf level of a nonclustered index is made up of index pages instead of data pages. The index pages on the leaf level of a nonclustered index contain key columns. Optionally, they might also contain a subset of other columns in the table as [included columns](#use-included-columns-in-nonclustered-indexes), to avoid retrieving them from the base table.

The row locators in nonclustered index rows are either a pointer to a row or are a clustered index key for a row, described as follows:

- If the table has a clustered index, or the index is on an indexed view, the row locator is the clustered index key for the row.

- If the table is a heap, which means it doesn't have a clustered index, the row locator is a pointer to the row. The pointer is built from the file identifier (ID), page number, and number of the row on the page. The whole pointer is known as a Row ID (RID).

Row locators also ensure uniqueness for nonclustered index rows. The following table describes how the Database Engine adds row locators to nonclustered indexes:

| Base table type | Nonclustered index type | Row locator |
| --- | --- | --- |
| **Heap** | | |
| | Nonunique | RID added to key columns |
| | Unique | RID added to included columns |
| **Unique clustered index** | | |
| | Nonunique | Clustered index keys added to key columns |
| | Unique | Clustered index keys added to included columns |
| **Non-unique clustered index** | | |
| | Nonunique | Clustered index keys and uniqueifier (when present) added to key columns |
| | Unique | Clustered index keys and uniqueifier (when present) added to included columns |

The Database Engine never stores a given column more than once in a nonclustered index. The index key order specified by the user when they create a nonclustered index is always honored: any row locator columns that need to be added to the key of a nonclustered index are added at the end of the key, following the columns specified in the index definition. Clustered index key row locators in a nonclustered index can be used in query processing, regardless of whether they are explicitly specified in the index definition or added implicitly.

The following examples show how row locators are implemented in nonclustered indexes:

| Clustered index | Nonclustered index definition | Nonclustered index definition with row locators | Explanation |
| --- | --- | --- | --- |
| Unique clustered index with key columns (`A`, `B`, `C`) | Nonunique nonclustered index with key columns (`B`, `A`) and included columns (`E`, `G`) | Key columns (`B`, `A`, `C`) and included columns (`E`, `G`) | The nonclustered index is nonunique, so the row locator needs to be present in the index keys. Columns `B` and `A` from the row locator are already present, so only column `C` is added. Column `C` is added to the end of the key column list. |
| Unique clustered index with key column (`A`) | Nonunique nonclustered index with key columns (`B`, `C`) and included column (`A`) | Key columns (`B`, `C`, `A`) | The nonclustered index is nonunique, so the row locator is added to the key. Column `A` isn't already specified as a key column, so it's added to the end of the key column list. Column `A` is now in the key, so there's no need to store it as an included column. |
| Unique clustered index with key column (`A`, `B`) | Unique nonclustered index with key column (`C`) | Key column (`C`) and included columns (`A`, `B`) | The nonclustered index is unique, so the row locator is added to the included columns. |

Nonclustered indexes have one row in [sys.partitions](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-partitions-transact-sql) for each partition used by the index, with `index_id > 1`. By default, a nonclustered index has a single partition. When a nonclustered index has multiple partitions, each partition has a B+ tree structure that contains the index rows for that specific partition. For example, if a nonclustered index has four partitions, there are four B+ tree structures, one in each partition.

Depending on the data types in the nonclustered index, each nonclustered index structure has one or more allocation units in which to store and manage the data for a specific partition. At a minimum, each nonclustered index has one `IN_ROW_DATA` allocation unit per partition that stores the index B+ tree pages. The nonclustered index also has one `LOB_DATA` allocation unit per partition if it contains large object (LOB) columns such as **nvarchar(max)**. Additionally, it has one `ROW_OVERFLOW_DATA` allocation unit per partition if it contains variable length columns that exceed the 8,060-byte row size limit.

The following illustration shows the structure of a nonclustered index in a single partition.

![Diagram showing the structure of a nonclustered index in a single partition.](<../../../_media/non_clustered_index_60cc18.png>)

<a id="Included_Columns"></a>

### Use included columns in nonclustered indexes

In addition to key columns, a nonclustered index can also have nonkey columns stored in the leaf level. These nonkey columns are called included columns and are specified in the `INCLUDE` clause of the `CREATE INDEX` statement.

An index with included nonkey columns can significantly improve query performance when it covers the query, that is, when all columns used in the query are in the index either as key or nonkey columns. Performance gains are achieved because the Database Engine can locate all the column values within the index; the base table isn't accessed, resulting in fewer disk I/O operations.

If a column must be retrieved by a query, but isn't used in the query predicates, aggregations, and sorts, add it as an included column and not as a key column. This has the following advantages:

- Included columns can use data types not allowed as index key columns.

- Included columns aren't considered by the Database Engine when calculating the number of index key columns or index key size. With included columns, you aren't limited by the 900-byte maximum key size. You can create wider indexes that cover more queries.

- When you move a column from the index key to included columns, index build takes less time because the index sort operation becomes faster.

If the table has a clustered index, the column or columns defined in the clustered index key are automatically added to each nonunique nonclustered index on the table. It's not necessary to specify them either in the nonclustered index key or as included columns.

#### Guidelines for indexes with included columns

Consider the following guidelines when you design nonclustered indexes with included columns:

- Included columns can only be defined in nonclustered indexes on tables or indexed views.

- All data types are allowed except **text**, **ntext**, and **image**.

- Computed columns that are deterministic and either precise or imprecise can be included columns. For more information, see [Indexes on computed columns](<../indexes_on_computed_columns.md>).

- As with key columns, computed columns derived from **image**, **ntext**, and **text** data types can be included columns as long as the computed column data type is allowed in an included column.

- Column names can't be specified in both the `INCLUDE` list and in the key column list.

- Column names can't be repeated in the `INCLUDE` list.

- At least one key column must be defined in an index. The maximum number of included columns is 1,023. This is the maximum number of table columns minus 1.

- Regardless of the presence of included columns, index key columns must follow the existing index size restrictions of 16 key columns maximum, and a total index key size of 900 bytes.

#### Design recommendations for indexes with included columns

Consider redesigning nonclustered indexes with a large index key size so that only columns used in query predicates, aggregations, and sorts are key columns. Make all other columns that cover the query included nonkey columns. In this way, you have all columns needed to cover the query, but the index key itself is small and efficient.

For example, assume that you want to design an index to cover the following query.

```sql
SELECT AddressLine1,
       AddressLine2,
       City,
       StateProvinceID,
       PostalCode
FROM Person.Address
WHERE PostalCode BETWEEN N'98000' AND N'99999';
```

To cover the query, each column must be defined in the index. Although you could define all columns as key columns, the key size would be 334 bytes. Because the only column used as search criteria is the `PostalCode` column, having a length of 30 bytes, a better index design would define `PostalCode` as the key column and include all other columns as nonkey columns.

The following statement creates an index with included columns to cover the query.

```sql
CREATE INDEX IX_Address_PostalCode
ON Person.Address (PostalCode)
    INCLUDE (AddressLine1, AddressLine2, City, StateProvinceID);
```

To validate that the index covers the query, create the index, then [display the estimated execution plan](<../../../04_Query_Processing/Execution_Plans/display_the_estimated_execution_plan.md>). If the execution plan shows an **Index Seek** operator for the `IX_Address_PostalCode` index, the query is covered by the index.

#### Performance considerations for indexes with included columns

Avoid creating indexes with a very large number of included columns. Even though the index might be covering for more queries, its performance benefit is decreased because:

- Fewer index rows fit on a page. This increases disk I/O and reduces cache efficiency.

- More disk space is required to store the index. In particular, adding **varchar(max)**, **nvarchar(max)**, **varbinary(max)**, or **xml** data types in included columns can significantly increase disk space requirements. This is because the column values are copied into the index leaf level. Therefore, they reside in both the index and the base table.

- Data modification performance decreases because many columns must be modified both in the based table and in the nonclustered index.

You have to determine whether the gains in query performance outweigh the decrease in data modification performance and the increase in disk space requirements.

<a id="Unique"></a>
