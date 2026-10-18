---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Pages_and_Extents/pages_and_extents_architecture_guide/01_Pages"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Pages_and_Extents"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/pages-and-extents-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Page and extent architecture guide - Pages

[← overview](<_index.md>) · [Extents →](<02_Extents.md>) · section 1/4 of [Page and extent architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - This guide describes the data structures used by pages and extents in the database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/pages-and-extents-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/pages-and-extents-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In a regular book, all content is written on pages. Similar to a book, the Database Engine writes all data rows on pages. The size of every page is the same: 8 KiB. In a book, most pages contain the data, or the main content of the book. Some pages contain metadata describing the content, for example, the table of contents and the index.

Similarly, most pages in the database contain actual rows of data. These are called *data pages*. *Text/LOB* pages also contain data, but are used only by large object (LOB) data types. *Index pages* contain index structures that help find data efficiently. Finally, a variety of *system pages* store the metadata describing the organization and properties of the data.

The following table describes page types.

| Page type | Type of stored data |
| --- | --- |
| Data | Data rows with all data. Data in columns using the LOB data types can also be partially stored on data pages. |
| Text/LOB | Data in columns using the LOB data types, such as **text**, **ntext**, **image**, **varchar(max)**, **nvarchar(max)**, **varbinary(max)**, **xml**, and **json**.<br /><br />Data in variable length columns when the data row exceeds 8 KiB, for columns using data types such as **varchar**, **nvarchar**, **varbinary**, and **sql_variant**. |
| Index | Btree index structures. |
| Global Allocation Map (GAM)<br /><br />Shared Global Allocation Map (SGAM) | Information about allocated and unallocated extents. |
| Page Free Space (PFS) | Information about page allocation and free space available on pages. |
| Index Allocation Map (IAM) | Information about the extents used by a heap or index in an allocation unit. |
| Bulk Changed Map (BCM) | Information about the extents modified by bulk operations since the last transaction log backup. |
| Differential Changed Map (DCM) | Information about the extents that have changed since the last full database backup. |

Each page begins with a 96-byte header that is used to store system information about the page. This information includes the page number, the page type, and can include other metadata such as the object ID and the index ID of the object and index that own the page.

A structure called the *slot array* is stored at the end of the page. Each 2-byte element in the slot array corresponds to a row stored on the page. A slot array element stores the byte offset of the row relative to the start of the page. The Database Engine uses these offsets to locate rows on a page.

When the Database Engine adds a row to an empty page, it stores the row immediately after the header. The slot array element for the first row is stored at the very end of the page. As more rows are added, they are stored one after another from the beginning to the end of the page, while the slot array grows from the end to the beginning of the page, as shown on the following diagram.

![Diagram of a data page.](<../../../_media/page_architecture_b1a2ec.png>)

As rows on a page are deleted or updated over time, free space might appear among remaining rows. When a new row is added, it might be stored in this free space, if the space is sufficient. This means that rows on a page might not be physically stored in any particular order. However, the Database Engine maintains the slot array entries in a logical order. As a result, rows on a page are also accessed in a logical order, for example the order defined by the key of the BTree index that owns the page.

### Large row support

To support large rows that don't fit on a single page, the part of the row that doesn't fit can be stored on other pages. The maximum size of data and overhead that can be contained in a single row on a page is 8,060 bytes.

The 8,060-byte restriction doesn't apply to the data in the columns using the LOB data types. By default for such columns, the data is stored in row if there's sufficient space. Otherwise, the row contains a 16-byte pointer to a separate tree of text/LOB pages storing the LOB data in a `LOB_DATA` allocation unit. The `large value types out of row` [table option](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_tableoption_transact_sql/_index.md>) controls this behavior.

The 8,060-byte restriction is relaxed for tables and indexes that contain variable length columns using the **varchar**, **nvarchar**, **varbinary**, **sql_variant**, or CLR user-defined data types. When the total row size of all fixed and variable length columns in a heap or index exceeds the 8,060-byte limitation, the Database Engine dynamically moves one or more variable length columns to pages in a `ROW_OVERFLOW_DATA` allocation unit, starting with the widest column.

This is done whenever an insert or update operation increases the total size of the row beyond the 8,060-byte limit. When a column is moved to a page in a `ROW_OVERFLOW_DATA` allocation unit, a 24-byte pointer on the original page in a `IN_ROW_DATA` allocation unit is maintained. If a subsequent operation reduces the row size, the Database Engine dynamically moves the columns back to the original data page.

For example, a table can be created with two columns: one **varchar(7000)** and another **varchar(2000)**. Individually, neither column exceeds 8,060 bytes, but combined they would do so if the entire width of each column is filled. If this happens, the Database Engine dynamically moves the **varchar(7000)** variable length column from the original page to the pages in a `ROW_OVERFLOW_DATA` allocation unit.

When a table or an index has **varchar**, **nvarchar**, **varbinary**, **sql_variant**, or CLR user-defined type columns that can exceed 8,060 bytes per row, consider the following:

- Moving columns to another page occurs dynamically as rows are lengthened based on update operations. Update operations that shorten rows can cause them to be moved back to the original page in a `IN_ROW_DATA` allocation unit.

  This data movement results in extra disk I/O. Query processing operations such as sorts or joins on large records that contain row-overflow data might be slower.

  Therefore, when you design a table with multiple **varchar**, **nvarchar**, **varbinary**, **sql_variant**, or CLR user-defined type columns, consider the percentage of rows that are likely to flow over and the frequency with which this overflow data is likely to be queried. To avoid slower performance, normalize the table to move some of these columns to another table to reduce or eliminate the likelihood of using row-overflow storage.

- The length of individual columns must still fall within the limit of 8,000 bytes for **varchar**, **nvarchar**, **varbinary**, **sql_variant**, and CLR user-defined type columns. Only their combined lengths can exceed the 8,060-byte row limit of a table.

- The sum of the lengths of other data type columns, for example **char**, **nchar**, and **int** data, must still be within the 8,060-byte row limit. However, columns using the LOB data types such as **varchar(max)**, **nvarchar(max)**, and **varbinary(max)** are exempt from the 8,060-byte row limit.

- The index key of a clustered index can't contain **varchar** columns that have data in a `ROW_OVERFLOW_DATA` allocation unit. If a clustered index is created on a **varchar** column and all existing data is in a `IN_ROW_DATA` allocation unit, but a subsequent `INSERT` or `UPDATE` statement pushes the data off-row, the statement fails. For more information, see [Index architecture and design guide](<../../../02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/_index.md>).

- You can include columns that contain row-overflow data as key or nonkey columns of a nonclustered index.

- The row size limit for tables that use [sparse columns](https://learn.microsoft.com/en-us/sql/relational-databases/tables/use-sparse-columns) is 8,018 bytes. During conversion between sparse and nonsparse columns, when the converted data plus existing data exceeds 8,018 bytes, [error 576](https://learn.microsoft.com/en-us/sql/relational-databases/errors-events/database-engine-events-and-errors-0-to-999) is returned. When columns are converted between sparse and nonsparse types, the Database Engine keeps a copy of the current row data. This temporarily doubles the storage that is required for the row.

- To obtain information about tables or indexes that might contain row-overflow data, use the [sys.dm_db_index_physical_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-index-physical-stats-transact-sql) dynamic management function. An index or partition has row-overflow data if the function returns rows where the `alloc_unit_type_desc` column is `ROW_OVERFLOW_DATA` and the `page_count` column is greater than 0.
