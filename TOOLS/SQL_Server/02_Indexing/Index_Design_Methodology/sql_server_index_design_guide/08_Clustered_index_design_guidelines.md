---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/08_Clustered_index_design_guidelines"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index architecture and design guide - Clustered index design guidelines

[← General index design guidelines - Index sort order design guidelines](<07_General_index_design_guidelines_In.md>) · [Nonclustered index design guidelines →](<09_Nonclustered_index_design_guidelin.md>) · section 8/16 of [Index architecture and design guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/16)** - Learn about designing efficient indexes in SQL Server and Azure SQL to achieve good database and application performance. Read about index architecture and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The clustered index stores all rows and all columns of a table. Rows are sorted in the order of index key values. There can only be one clustered index per table.

The term **base table** can refer either to a clustered index or to a heap. A heap is an *unsorted* data structure on disk that contains all rows and all columns of a table.

With a few exceptions, every table should have a clustered index. The desirable properties of the clustered index are:

| Property | Description |
| --- | --- |
| **Narrow** | The clustered index key is a part of any nonclustered index on the same base table. A narrow key, or a key where the total length of key columns is small, reduces the storage, I/O, and memory overhead of all indexes on a table.<br /><br />To calculate the key length, add up the storage sizes for the data types used by key columns. For more information, see [Data type categories](https://learn.microsoft.com/en-us/sql/t-sql/data-types/data-types-transact-sql#data-type-categories). |
| **Unique** | If the clustered index isn't unique, a 4-byte internal uniqueifier column is automatically added to the index key to ensure uniqueness. Adding an existing unique column to the clustered index key avoids the storage, I/O, and memory overhead of the uniqueifier column in all indexes on a table. Additionally, the query optimizer can generate more efficient query plans when an index is unique. |
| **Ever-increasing** | In an ever-increasing index, data is always added on the last page of the index. This avoids page splits in the middle of the index, which reduce [page density](<../../Index_Maintenance/reorganize_and_rebuild_indexes/01_Concepts_index_fragmentation_and_p.md#concepts-index-fragmentation-and-page-density>) and decrease performance. |
| **Immutable** | The clustered index key is a part of any nonclustered index. When a key column of a clustered index is modified, a change must also be made in all nonclustered indexes, which adds a CPU, logging, I/O, and memory overhead. The overhead is avoided if the key columns of the clustered index are immutable. |
| **Has not nullable columns only** | If a row has nullable columns, it must include an internal structure called a *NULL block*, which adds 3-4 bytes of storage per row in an index. Making all columns of the clustered index not nullable avoids this overhead. |
| **Has fixed width columns only** | Columns using variable width data types such as **varchar** or **nvarchar** use an additional 2 bytes per value compared to fixed width data types. Using fixed width data types such as **int** avoids this overhead in all indexes on the table. |

Satisfying as many of these properties as possible when designing a clustered index makes not only the clustered index, but also all nonclustered indexes on the same table more efficient. Performance is improved by avoiding storage, I/O, and memory overheads.

For example, a clustered index key with a single **int** or **bigint** not nullable column has all of these properties if it's populated by an `IDENTITY` clause or a default constraint using a [sequence](https://learn.microsoft.com/en-us/sql/relational-databases/sequence-numbers/sequence-numbers) and isn't updated after a row is inserted.

Conversely, a clustered index key with a single **uniqueidentifier** column is wider because it uses 16 bytes of storage instead of 4 bytes for **int** and 8 bytes for **bigint**, and doesn't satisfy the **ever-increasing** property unless the values are generated sequentially.

> **Tip**
> When you create a `PRIMARY KEY` constraint, a unique index supporting the constraint is created automatically. By default, this index is clustered; however, if this index doesn't satisfy the desired properties of the clustered index, you can create the constraint as nonclustered and create a different clustered index instead.

If you don't create a clustered index, the table is stored as a heap, which is generally not recommended.

### Clustered index architecture

Rowstore indexes are organized as B+ trees. Each page in an index B+ tree is called an index node. The top node of the B+ tree is called the root node. The bottom nodes in the index are called the leaf nodes. Any index levels between the root and the leaf nodes are collectively known as intermediate levels. In a clustered index, the leaf nodes contain the data pages of the underlying table. The root and intermediate level nodes contain index pages holding index rows. Each index row contains a key value and a pointer to either an intermediate level page in the B+ tree, or a data row in the leaf level of the index. The pages in each level of the index are linked in a doubly linked list.

Clustered indexes have one row in [sys.partitions](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-partitions-transact-sql) for each partition used by the index, with `index_id = 1`. By default, a clustered index has a single partition. When a clustered index has multiple partitions, each partition has a separate B+ tree structure that contains the data for that specific partition. For example, if a clustered index has four partitions, there are four B+ tree structures, one in each partition.

Depending on the data types in the clustered index, each clustered index structure has one or more allocation units in which to store and manage the data for a specific partition. At a minimum, each clustered index has one `IN_ROW_DATA` allocation unit per partition. The clustered index also has one `LOB_DATA` allocation unit per partition if it contains large object (LOB) columns such as **nvarchar(max)**. It also has one `ROW_OVERFLOW_DATA` allocation unit per partition if it contains variable length columns that exceed the 8,060-byte row size limit.

The pages in the B+ tree structure are ordered on the value of the clustered index key. All inserts are made on the page where the key value in the inserted row fits in the ordering sequence among existing pages. Within a page, rows aren't necessarily stored in any physical order. However, the page maintains a logical ordering of rows using an internal structure called a *slot array*. Entries in the slot array are maintained in the index key order.

This illustration shows the structure of a clustered index in a single partition.

![Diagram showing the structure of a clustered index in a single partition.](<../../../_media/clustered_index_94e19f.png>)

<a id="Nonclustered"></a>
