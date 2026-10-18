---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/access_filestream_data_with_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/access-filestream-data-with-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access FILESTREAM data with Transact-SQL

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/blob/access-filestream-data-with-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Transact-SQL INSERT, UPDATE, and DELETE statements to access and manage FILESTREAM data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/access-filestream-data-with-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/blob/access-filestream-data-with-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article describes how to use the Transact-SQL INSERT, UPDATE, and DELETE statements to manage FILESTREAM data.

> **Note**
> The examples in this article require the FILESTREAM-enabled database and table that are created in [Create a FILESTREAM-Enabled Database](<create_a_filestream_enabled_database.md>) and [Create a Table for Storing FILESTREAM Data](<create_a_table_for_storing_filestream_data.md>).

## <a id="ins"></a> Insert a row that contains FILESTREAM data

To add a row to a table that supports FILESTREAM data, use the Transact-SQL INSERT statement. When you insert data into a FILESTREAM column, you can insert NULL or a **varbinary(max)** value.

### Insert NULL

The following example shows how to insert `NULL`. When the FILESTREAM value is `NULL`, the Database Engine doesn't create a file in the file system.

### Insert a zero-length record

The following example shows how to use `INSERT` to create a zero-length record. This is useful for when you want to obtain a file handle, but will be manipulating the file by using Win32 APIs.

### Create a data file

The following example shows how to use `INSERT` to create a file that contains data. The Database Engine converts the string `Seismic Data` to a `varbinary(max)` value. FILESTREAM creates the Windows file if it doesn't already exist. The data is then added to the data file.

When you select all data from the `Archive.dbo.Records` table, the results are similar to the results that are shown in the following table. However, the `Id` column will contain different GUIDs.

| ID | SerialNumber | Chart |
| --- | --- | --- |
| `C871B90F-D25E-47B3-A560-7CC0CA405DAC` | `1` | `NULL` |
| `F8F5C314-0559-4927-8FA9-1535EE0BDF50` | `2` | `0x` |
| `7F680840-B7A4-45D4-8CD5-527C44D35B3F` | `3` | `0x536569736D69632044617461` |

## <a id="upd"></a> Update FILESTREAM data

You can use Transact-SQL to update the data in the file system file, but you might not want to when streaming large amounts of data to a file.

The following example replaces any text in the file record with the text `Xray 1`.

## <a id="del"></a> Delete FILESTREAM data

When you delete a row that contains a FILESTREAM field, you also delete its underlying file system files. The only way to delete a row, and therefore the file, is to use the Transact-SQL DELETE statement.

The following example shows how to delete a row and its associated file system files.

When you select all data from the `Archive.dbo.Records` table, the row is gone, and you can no longer use the associated file.

> **Note**
> The underlying files are removed by the FILESTREAM garbage collector.

## Check whether a table or database contains FILESTREAM data

To find out whether a database or table contains FILESTREAM data, you must query the system views.

The following extended example shows the steps to create a new database, create tables which have FILESTREAM data, and query system views to see whether the tables, and the database itself, contain FILESTREAM data.

## Related content

- [Enable and configure FILESTREAM](<enable_and_configure_filestream.md>)
- [Avoid conflicts with database operations in FILESTREAM applications](<avoid_conflicts_with_database_operations_in_f.md>)
