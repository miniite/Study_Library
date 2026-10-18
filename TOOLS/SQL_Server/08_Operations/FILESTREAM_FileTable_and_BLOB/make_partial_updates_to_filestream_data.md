---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/make_partial_updates_to_filestream_data"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/make-partial-updates-to-filestream-data"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Make Partial Updates to FILESTREAM Data

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/blob/make-partial-updates-to-filestream-data)

<!-- explainer:start -->
> **From Microsoft Learn** - Discover how to use the FSCTL_SQL_FILESTREAM_FETCH_OLD_CONTENT value to make partial updates to FILESTREAM BLOB data. View an example of a partial update.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/make-partial-updates-to-filestream-data](https://learn.microsoft.com/en-us/sql/relational-databases/blob/make-partial-updates-to-filestream-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  An application uses FSCTL_SQL_FILESTREAM_FETCH_OLD_CONTENT to make partial updates to FILESTREAM BLOB data. The [DeviceIoControl](https://learn.microsoft.com/en-us/windows/win32/api/ioapiset/nf-ioapiset-deviceiocontrol) function passes this value and the handle that is returned from [OpenSqlFilestream](<access_filestream_data_with_opensqlfilestream.md>) to the FILESTREAM driver. The driver then forces a server-side copy of the current FILESTREAM data into the file that is referenced by the handle. If the application issues the FSCTL_SQL_FILESTREAM_FETCH_OLD_CONTENT value after the handle has been written to, the last write operation persists and previous write operations that were made to the handle are lost.  
  
> **Note**
>  FILESTREAM relies on the [SMB protocol](https://learn.microsoft.com/en-us/windows/win32/fileio/microsoft-smb-protocol-and-cifs-protocol-overview) for remote access.  
  
## Example  
 The following example shows you how to use the `FSCTL_SQL_FILESTREAM_FETCH_OLD_CONTENT` value to perform a partial update of an inserted FILESTREAM BLOB.  
  
> **Note**
>  This example requires the FILESTREAM-enabled database and table that are created in [Create a FILESTREAM-Enabled Database](<create_a_filestream_enabled_database.md>) and [Create a Table for Storing FILESTREAM Data](<create_a_table_for_storing_filestream_data.md>).  
  
 [!code-cpp[FILESTREAM#FS_CPP_FSCTL](https://learn.microsoft.com/en-us/sql/relational-databases/blob/codesnippet/cpp/make-partial-updates-to-_1.cpp)]  
  
## Related content

- [Access FILESTREAM Data with OpenSqlFilestream](<access_filestream_data_with_opensqlfilestream.md>)
- [Create Client Applications for FILESTREAM Data](<create_client_applications_for_filestream_dat.md>)
