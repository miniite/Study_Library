---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/table_and_row_size_in_memory_optimized_tables/02_Compute_row_body_size"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/table-and-row-size-in-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Table and row size in memory-optimized tables - Compute row body size

[← Compute table size](<01_Compute_table_size.md>) · [Example: Table and row size computation →](<03_Example_Table_and_row_size_computa.md>) · section 2/3 of [Table and row size in memory-optimized tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about table and row size for memory-optimized tables. You can create a table with multiple large and LOB columns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/table-and-row-size-in-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/table-and-row-size-in-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The rows in a memory-optimized table have the following components:

- The row header contains the timestamp necessary to implement row versioning. The row header also contains the index pointer to implement the row chaining in the hash buckets (described previously).

- The row body contains the actual column data, which includes some auxiliary information like the null array for nullable columns and the offset array for variable-length data types.

The following figure illustrates the row structure for a table that has two indexes:

![Diagram of row structure for a table that has two indexes.](<../../../_media/row_structure_e1e580.png>)

The begin and end timestamps indicate the period in which a particular row version is valid. Transactions that start in this interval can see this row version. For more information, see [Transactions with Memory-Optimized Tables](<../transactions_with_memory_optimized_tables/_index.md>).

The index pointers point to the next row in the chain belonging to the hash bucket. The following figure illustrates the structure of a table with two columns (name, city), and with two indexes, one on the column name, and one on the column city.

![Diagram of structure of a table with two columns and indexes.](<../../../_media/structure_columns_indexes_b63da2.png>)

In this figure, the names `John` and `Jane` are hashed to the first bucket. `Susan` is hashed to the second bucket. The cities `Beijing` and `Bogota` are hashed to the first bucket. `Paris` and `Prague` are hashed to the second bucket.

Thus, the chains for the hash index on name are as follows:

- First bucket: `(John, Beijing)`; `(John, Paris)`; `(Jane, Prague)`
- Second bucket: `(Susan, Bogota)`

The chains for the index on city are as follows:

- First bucket: `(John, Beijing)`, `(Susan, Bogota)`
- Second bucket: `(John, Paris)`, `(Jane, Prague)`

An end timestamp &infin; (infinity) indicates that this is the currently valid version of the row. The row wasn't updated or deleted since this row version was written.

For a time greater than `200`, the table contains the following rows:

| Name | City |
| --- | --- |
| John | Beijing |
| Jane | Prague |

However, any active transaction with begin time `100`, see the following version of the table:

| Name | City |
| --- | --- |
| John | Paris |
| Jane | Prague |
| Susan | Bogota |

The calculation of `<row body size>` is discussed in the following table.

There are two different computations for row body size: computed size and the actual size:

- The computed size, denoted with *computed row body size*, is used to determine if the row size limitation of 8,060 bytes is exceeded.

- The actual size, denoted with *actual row body size*, is the actual storage size of the row body in memory and in the checkpoint files.

Both *computed row body size* and *actual row body size* are calculated similarly. The only difference is the calculation of the size of **(n)varchar(*i*)** and **varbinary(*i*)** columns, as reflected at the bottom of the following table. The computed row body size uses the declared size *i* as the size of the column, while the actual row body size uses the actual size of the data.

The following table describes the calculation of the row body size, given as `<actual row body size> = SUM(<size of shallow types>) + 2 + 2 * <number of deep type columns>`.

| Section | Size | Comments |
| --- | --- | --- |
| **Shallow type columns** | `SUM(<size of shallow types>)`. Size in bytes of the individual types is as follows:<br /><br />**bit**: `1`<br />**tinyint**: `1`<br />**smallint**: `2`<br />**int**: `4`<br />**real**: `4`<br />**smalldatetime**: `4`<br />**smallmoney**: `4`<br />**bigint**: `8`<br />**datetime**: `8`<br />**datetime2**: `8`<br />**float**: `8`<br />**money**: `8`<br />**numeric** (precision <= 18): `8`<br />**time**: `8`<br />**numeric**(precision > 18): `16`<br />**uniqueidentifier**: `16` | |
| **Shallow column padding** | Possible values are:<br /><br />`1` if there are deep type columns and the total data size of the shallow columns is as odd number.<br /><br />`0` otherwise | Deep types are the types **(var)binary** and **(n)(var)char**. |
| **Offset array for deep type columns** | Possible values are:<br /><br />`0` if there are no deep type columns<br /><br />`2 + 2 * <number of deep type columns>` otherwise | Deep types are the types **(var)binary** and **(n)(var)char**. |
| **Null array** | `<number of nullable columns> / 8` rounded up to full bytes. | The array has 1 bit per nullable column. This is rounded up to full bytes. |
| **Null array padding** | Possible values are:<br /><br />`1` if there are deep type columns, and the size of the `NULL` array is an odd number of bytes.<br />`0` otherwise | Deep types are the types **(var)binary** and **(n)(var)char**. |
| **Padding** | If there are no deep type columns: `0`<br /><br />If there are deep type columns, 0 - 7 bytes of padding is added, based on the largest alignment required by a shallow column. Each shallow column requires alignment equal to its size as documented previously, except that GUID columns need alignment of 1 byte (not 16) and numeric columns always need alignment of 8 bytes (never 16). The largest alignment requirement among all shallow columns is used. 0 - 7 bytes of padding is added in such a way that the total size so far (without the deep type columns) is a multiple of the required alignment. | Deep types are the types **(var)binary** and **(n)(var)char**. |
| **Fixed-length deep type columns** | `SUM(<size of fixed length deep type columns>)`<br /><br />The size of each column is as follows:<br /><br />`i` for **char(*i*)** and **binary(*i*)**.<br />`2 * i` for **nchar(*i*)** | Fixed-length deep type columns are columns of type **char(*i*)**, **nchar(*i*)**, or **binary(*i*)**. |
| **Variable length deep type columns *computed size*** | `SUM(<computed size of variable length deep type columns>)`<br /><br />The computed size of each column is as follows:<br /><br />`i` for **varchar(*i*)** and **varbinary(*i*)**<br /><br />`2 * i` for **nvarchar(*i*)** | This row only applied to *computed row body size*.<br /><br />Variable-length deep type columns are columns of type **varchar(*i*)**, **nvarchar(*i*)**, or **varbinary(*i*)**. The computed size is determined by the max length (`i`) of the column. |
| **Variable length deep type columns *actual size*** | `SUM(<actual size of variable length deep type columns>)`<br /><br />The actual size of each column is as follows:<br /><br />`n`, where *n* is the number of characters stored in the column, for **varchar(*i*)**.<br /><br />`2 * n`, where *n* is the number of characters stored in the column, for **nvarchar(*i*)**.<br /><br />`n`, where *n* is the number of bytes stored in the column, for **varbinary(*i*)**. | This row only applied to *actual row body size*.<br /><br />The actual size is determined by the data stored in the columns in the row. |
