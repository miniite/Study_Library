---
id: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference/create_index_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE INDEX (Transact-SQL)

**Learn page, split into 16 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - The CREATE INDEX statement creates a relational index on a table or view.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Creates a relational index on a table or view. Also called a rowstore index because it is either a clustered or nonclustered B-tree index. You can create a rowstore index before there is data in the table. Use a rowstore index to improve query performance, especially when the queries select from specific columns or require values to be sorted in a particular order.

> **Note**
> Documentation uses the term B-tree generally in reference to indexes. In rowstore indexes, the Database Engine implements a B+ tree. This does not apply to columnstore indexes or indexes on memory-optimized tables. For more information, see the [SQL Server and Azure SQL index architecture and design guide](<../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>).

Azure Synapse Analytics currently doesn't support unique constraints. Any examples referencing unique constraints are only applicable to SQL Server, Azure SQL Database, SQL database in Microsoft Fabric, and Azure SQL Managed Instance.

For information on index design guidelines, refer to the [SQL Server index design guide](<../../Index_Design_Methodology/sql_server_index_design_guide/_index.md>).

**Examples:**

1. Create a nonclustered index on a table or view

    ```sql
    CREATE INDEX index1 ON schema1.table1 (column1);
    ```

1. Create a clustered index on a table and use a 3-part name for the table

    ```sql
    CREATE CLUSTERED INDEX index1 ON database1.schema1.table1 (column1);
    ```

1. Create a nonclustered index with a unique constraint and specify the sort order

    ```sql
    CREATE UNIQUE INDEX index1 ON schema1.table1 (column1 DESC, column2 ASC, column3 DESC);
    ```

**Key scenario:**

Starting with SQL Server 2016 (13.x), in Azure SQL Database, SQL database in Microsoft Fabric, and in Azure SQL Managed Instance, you can use a nonclustered index on a columnstore index to improve data warehousing query performance. For more information, see [Columnstore indexes - data warehouse](<../../Columnstore/Columnstore_Architecture/columnstore_indexes_data_warehouse.md>).

For additional types of indexes, see:

- [CREATE XML INDEX](<../../Special_Indexes/create_xml_index_transact_sql/_index.md>)
- [CREATE SPATIAL INDEX](<../../Special_Indexes/create_spatial_index_transact_sql/_index.md>)
- [CREATE COLUMNSTORE INDEX](<../../Columnstore/Columnstore_Architecture/create_columnstore_index_transact_sql/_index.md>)

![](<../../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Sections (read in order)

1. [Syntax](<01_Syntax.md>)
2. [Arguments](<02_Arguments.md>)
3. [Remarks](<03_Remarks.md>)
4. [Partitioned indexes](<04_Partitioned_indexes.md>)
5. [Filtered indexes](<05_Filtered_indexes.md>)
6. [Index key size](<06_Index_key_size.md>)
7. [Computed columns](<07_Computed_columns.md>)
8. [DROP_EXISTING clause](<08_DROP_EXISTING_clause.md>)
9. [ONLINE option](<09_ONLINE_option.md>)
10. [Sequential keys](<10_Sequential_keys.md>)
11. [Data compression](<11_Data_compression.md>)
12. [Index statistics](<12_Index_statistics.md>)
13. [Examples: All versions. Uses the AdventureWorks database](<13_Examples_All_versions_Uses_the_Adv.md>)
14. [Examples: SQL Server, Azure SQL Database, SQL database in Fabric](<14_Examples_SQL_Server_Azure_SQL_Data.md>)
15. [Examples: Azure Synapse Analytics](<15_Examples_Azure_Synapse_Analytics.md>)
16. [Related content](<16_Related_content.md>)
