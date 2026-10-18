---
id: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/create_partitioned_tables_and_indexes/05_Query_metadata_of_partitioned_tabl"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/partitions/create-partitioned-tables-and-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create partitioned tables and indexes - Query metadata of partitioned tables and indexes

[← Partition a table with SSMS](<04_Partition_a_table_with_SSMS.md>) · [Related content →](<06_Related_content.md>) · section 5/6 of [Create partitioned tables and indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Create partitioned tables and indexes
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/partitions/create-partitioned-tables-and-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/create-partitioned-tables-and-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can query metadata to determine if a table is partitioned, the boundary points for a partitioned table, the partitioning column for a partitioned table, the number of rows in each partition, and if [data compression](https://learn.microsoft.com/en-us/sql/relational-databases/data-compression/data-compression) has been implemented on partitions.

### Determine if a table is partitioned

The following query returns one or more rows if the table `PartitionTable` is partitioned, or if any nonclustered indexes on the table are partitioned. If the table isn't partitioned and no nonclustered indexes on the table are partitioned, no rows are returned.

```sql
SELECT SCHEMA_NAME(t.schema_id) AS SchemaName, *
FROM sys.tables AS t
JOIN sys.indexes AS i
    ON t.[object_id] = i.[object_id]
JOIN sys.partition_schemes ps
    ON i.data_space_id = ps.data_space_id
WHERE t.name = 'PartitionTable';
GO
```

### Determine the boundary values for a partitioned table

The following query returns the boundary values for each partition in the `PartitionTable` table.

The query uses the `type` column in [sys.indexes](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-indexes-transact-sql) to return only information for the clustered index of the table, or for the base table if the table is a [heap](<../../../01_Architecture_and_Storage/Heaps_and_Forwarded_Records/heaps_tables_without_clustered_indexes/_index.md>). To include any partitioned nonclustered indexes in the query results, remove or comment out `AND i.type <= 1` from the query.

```sql
SELECT SCHEMA_NAME(t.schema_id) AS SchemaName, t.name AS TableName, i.name AS IndexName,
    p.partition_number, p.partition_id, i.data_space_id, f.function_id, f.type_desc,
    r.boundary_id, r.value AS BoundaryValue
FROM sys.tables AS t
JOIN sys.indexes AS i
    ON t.object_id = i.object_id
JOIN sys.partitions AS p
    ON i.object_id = p.object_id AND i.index_id = p.index_id
JOIN  sys.partition_schemes AS s
    ON i.data_space_id = s.data_space_id
JOIN sys.partition_functions AS f
    ON s.function_id = f.function_id
LEFT JOIN sys.partition_range_values AS r
    ON f.function_id = r.function_id and r.boundary_id = p.partition_number
WHERE
    t.name = 'PartitionTable'
    AND i.type <= 1
ORDER BY SchemaName, t.name, i.name, p.partition_number;
```

### Determine the partition column for a partitioned table

The following query returns the name of the partitioning column for table `PartitionTable`.

The query uses the `type` column in [sys.indexes](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-indexes-transact-sql) to return only information for the clustered index of the table, or for the base table if the table is a [heap](<../../../01_Architecture_and_Storage/Heaps_and_Forwarded_Records/heaps_tables_without_clustered_indexes/_index.md>). To include any partitioned nonclustered indexes in the query results, remove or comment out `AND i.type <= 1` from the query.

```sql
SELECT
    t.[object_id] AS ObjectID
    , SCHEMA_NAME(t.schema_id) AS SchemaName
    , t.name AS TableName
    , ic.column_id AS PartitioningColumnID
    , c.name AS PartitioningColumnName
    , i.name as IndexName
FROM sys.tables AS t
JOIN sys.indexes AS i
    ON t.[object_id] = i.[object_id]
    AND i.[type] <= 1 -- clustered index or a heap
JOIN sys.partition_schemes AS ps
    ON ps.data_space_id = i.data_space_id
JOIN sys.index_columns AS ic
    ON ic.[object_id] = i.[object_id]
    AND ic.index_id = i.index_id
    AND ic.partition_ordinal >= 1 -- because 0 = non-partitioning column
JOIN sys.columns AS c
    ON t.[object_id] = c.[object_id]
    AND ic.column_id = c.column_id
WHERE t.name = 'PartitionTable';
GO
```

### Determine the rows describe the possible range of values in each partition

The following query returns the rows by partition for table `PartitionTable`, and a description of the 'comparison operators' for the partition function in use. *Query original provided by Kalen Delaney.*

The query uses the `type` column in [sys.indexes](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-indexes-transact-sql) to return only information for the clustered index of the table, or for the base table if the table is a [heap](<../../../01_Architecture_and_Storage/Heaps_and_Forwarded_Records/heaps_tables_without_clustered_indexes/_index.md>). To include any partitioned nonclustered indexes in the query results, remove or comment out `AND i.type <= 1` from the query.

```sql
SELECT SCHEMA_NAME(t.schema_id) AS SchemaName, t.name AS TableName, i.name AS IndexName,
    p.partition_number AS PartitionNumber, f.name AS PartitionFunctionName, p.rows AS Rows, rv.value AS BoundaryValue,
CASE WHEN ISNULL(rv.value, rv2.value) IS NULL THEN 'N/A'
ELSE
    CASE WHEN f.boundary_value_on_right = 0 AND rv2.value IS NULL THEN '>='
        WHEN f.boundary_value_on_right = 0 THEN '>'
        ELSE '>='
    END + ' ' + ISNULL(CONVERT(varchar(64), rv2.value), 'Min Value') + ' ' +
        CASE f.boundary_value_on_right WHEN 1 THEN 'and <'
                ELSE 'and <=' END
        + ' ' + ISNULL(CONVERT(varchar(64), rv.value), 'Max Value')
END AS TextComparison
FROM sys.tables AS t
JOIN sys.indexes AS i
    ON t.object_id = i.object_id
JOIN sys.partitions AS p
    ON i.object_id = p.object_id AND i.index_id = p.index_id
JOIN  sys.partition_schemes AS s
    ON i.data_space_id = s.data_space_id
JOIN sys.partition_functions AS f
    ON s.function_id = f.function_id
LEFT JOIN sys.partition_range_values AS r
    ON f.function_id = r.function_id and r.boundary_id = p.partition_number
LEFT JOIN sys.partition_range_values AS rv
    ON f.function_id = rv.function_id
    AND p.partition_number = rv.boundary_id
LEFT JOIN sys.partition_range_values AS rv2
    ON f.function_id = rv2.function_id
    AND p.partition_number - 1= rv2.boundary_id
WHERE
    t.name = 'PartitionTable'
    AND i.type <= 1
ORDER BY t.name, p.partition_number;
```

The `TextComparison` column describes the possible range of values in each partition based on the definition of the [partition function](<../partitioned_tables_and_indexes/02_Components_and_concepts.md#partition-function>). Here's a view of example results from the query:

| SchemaName | TableName | IndexName | PartitionNumber | PartitionFunctionName | rows | BoundaryValue | TextComparison |
| --- | --- | --- | --- | --- | --- | --- | --- |
| dbo | PartitionTable | PK_PartitionTable | 1 | PFTest | 0 | 2022-03-01 00:00:00.000 | >= Min Value and < Mar 1 2022 12:00AM |
| dbo | PartitionTable | PK_PartitionTable | 2 | PFTest | 2 | 2022-04-01 00:00:00.000 | >= Mar 1 2022 12:00AM and < Apr 1 2022 12:00AM |
| dbo | PartitionTable | PK_PartitionTable | 3 | PFTest | 1 | 2022-05-01 00:00:00.000 | >= Apr 1 2022 12:00AM and < May 1 2022 12:00AM |
| dbo | PartitionTable | PK_PartitionTable | 4 | PFTest | 0 | 2022-06-01 00:00:00.000 | >= May 1 2022 12:00AM and < Jun 1 2022 12:00AM |
| dbo | PartitionTable | PK_PartitionTable | 5 | PFTest | 1 | 2022-07-01 00:00:00.000 | >= Jun 1 2022 12:00AM and < Jul 1 2022 12:00AM |
| dbo | PartitionTable | PK_PartitionTable | 6 | PFTest | 0 | NULL | >= Jul 1 2022 12:00AM and < Max Value |

## Limitations

Learn about limitations as well as performance considerations for partitioning in [Limitations](<../partitioned_tables_and_indexes/03_Limitations.md#limitations>)
