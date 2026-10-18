---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/create_client_applications_for_filestream_dat"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/create-client-applications-for-filestream-data"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create Client Applications for FILESTREAM Data

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/blob/create-client-applications-for-filestream-data)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Win32 APIs to create client applications that access FILESTREAM data. See available functions, required steps, examples, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/create-client-applications-for-filestream-data](https://learn.microsoft.com/en-us/sql/relational-databases/blob/create-client-applications-for-filestream-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  You can use Win32 APIs to read and write data to a FILESTREAM BLOB. The following steps are required:  
  
-   Read the FILESTREAM file path.  
  
-   Read the current transaction context.  
  
-   Obtain a Win32 handle and use the handle to read and write data to the FILESTREAM BLOB.  
  
> **Note**
>  The examples in this topic require the FILESTREAM-enabled database and table that are created in [Create a FILESTREAM-Enabled Database](<create_a_filestream_enabled_database.md>) and [Create a Table for Storing FILESTREAM Data](<create_a_table_for_storing_filestream_data.md>).  
  
##  <a name="func"></a> Functions for Working with FILESTREAM Data  
 When you use FILESTREAM to store binary large object (BLOB) data, you can use Win32 APIs to work with the files. To support working with FILESTREAM BLOB data in Win32 applications, SQL Server provides the following functions and API:  
  
-   [PathName](<../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/pathname_transact_sql.md>) returns a path as a token to a BLOB. An application uses this token to obtain a Win32 handle and operate on BLOB data.  
  
     When the database that contains FILESTREAM data belongs to an Always On availability group, then the PathName function returns a virtual network name (VNN) instead of a computer name.  
  
-   [GET_FILESTREAM_TRANSACTION_CONTEXT()](<get_filestream_transaction_context_transact_s.md>) returns a token that represents the current transaction of a session. An application uses this token to bind FILESTREAM file system streaming operations to the transaction.  
  
-   The [OpenSqlFilestream API](<access_filestream_data_with_opensqlfilestream.md>) obtains a Win32 file handle. The application uses the handle to stream the FILESTREAM data, and can then pass the handle to the following Win32 APIs: [ReadFile](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-readfile), [WriteFile](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-writefile), [TransmitFile](https://learn.microsoft.com/en-us/windows/win32/api/mswsock/nf-mswsock-transmitfile), [SetFilePointer](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-setfilepointer), [SetEndOfFile](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-setendoffile), or [FlushFileBuffers](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-flushfilebuffers). If the application calls any other API by using the handle, an ERROR_ACCESS_DENIED error is returned. The application should close the handle by using [CloseHandle](https://learn.microsoft.com/en-us/windows/win32/api/handleapi/nf-handleapi-closehandle).  
  
 All FILESTREAM data container access is performed in a SQL Server transaction. Transact-SQL statements can be executed in the same transaction to maintain consistency between SQL data and FILESTREAM data.  
  
##  <a name="steps"></a> Steps for Accessing FILESTREAM Data  
  
###  <a name="path"></a> Reading the FILESTREAM File Path  
 Each cell in a FILESTREAM table has a file path that is associated with it. To read the path, use the **PathName** property of a **varbinary(max)** column in a Transact-SQL statement. The following example shows how to read the file path of a **varbinary(max)** column.  
  
 :::code language="sql" source="codesnippet/tsql/create-client-applicatio_1.sql":::
  
###  <a name="trx"></a> Reading the Transaction Context  
 To obtain the current transaction context, use the Transact-SQL [GET_FILESTREAM_TRANSACTION_CONTEXT()](<get_filestream_transaction_context_transact_s.md>) function. The following example shows how to begin a transaction and read the current transaction context.  
  
 :::code language="sql" source="codesnippet/tsql/create-client-applicatio_2.sql":::
  
###  <a name="handle"></a> Obtaining a Win32 File Handle  
 To obtain a Win32 file handle, call the OpenSqlFilestream API. This API is exported from the sqlncli.dll file. The returned handle can be passed to any of the following Win32 APIs: [ReadFile](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-readfile), [WriteFile](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-writefile), [TransmitFile](https://learn.microsoft.com/en-us/windows/win32/api/mswsock/nf-mswsock-transmitfile), [SetFilePointer](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-setfilepointer), [SetEndOfFile](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-setendoffile), or [FlushFileBuffers](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-flushfilebuffers). The following examples show you how to obtain a Win32 File handle and use it to read and write data to a FILESTREAM BLOB.  
  
 [!code-cs[FILESTREAM#FS_CS_ReadAndWriteBLOB](https://learn.microsoft.com/en-us/sql/relational-databases/blob/codesnippet/csharp/create-client-applicatio_3.cs)]  
  
 [!code-vb[FILESTREAM#FS_VB_ReadAndWriteBLOB](https://learn.microsoft.com/en-us/sql/relational-databases/blob/codesnippet/visualbasic/create-client-applicatio_4.vb)]  
  
 [!code-cpp[FILESTREAM#FS_CPP_WriteBLOB](https://learn.microsoft.com/en-us/sql/relational-databases/blob/codesnippet/cpp/create-client-applicatio_5.cpp)]  
  
##  <a name="best"></a> Best Practices for Application Design and Implementation  
  
-   When you are designing and implementing applications that use FILESTREAM, consider the following guidelines:  
  
-   Use NULL instead of 0x to represent a non-initialized FILESTREAM column. The 0x value causes a file to be created, and NULL does not.  
  
-   Avoid insert and delete operations in tables that contain nonnull FILESTREAM columns. Insert and delete operations can modify the FILESTREAM tables that are used for garbage collection. This can cause an application's performance to decrease over time.  
  
-   In applications that use replication, use NEWSEQUENTIALID() instead of NEWID(). NEWSEQUENTIALID() performs better than NEWID() for GUID generation in these applications.  
  
-   The FILESTREAM API is designed for Win32 streaming access to data. Avoid using Transact-SQL to read or write FILESTREAM binary large objects (BLOBs) that are larger than 2 MB. If you must read or write BLOB data from Transact-SQL, make sure that all BLOB data is consumed before you try to open the FILESTREAM BLOB from Win32. Failure to consume all the Transact-SQL data might cause any successive FILESTREAM open or close operations to fail.  
  
-   Avoid Transact-SQL statements that update, append or prepend data to the FILESTREAM BLOB. This causes the BLOB data to be spooled into the tempdb database and then back into a new physical file.  
  
-   Avoid appending small BLOB updates to a FILESTREAM BLOB. Each append causes the underlying FILESTREAM files to be copied. If an application has to append small BLOBs, write the BLOBs into a **varbinary(max)** column, and then perform a single write operation to the FILESTREAM BLOB when the number of BLOBs reaches a predetermined limit.  
  
-   Avoid retrieving the data length of lots of BLOB files in an application. This is a time-consuming operation because the size is not stored in the SQL Server Database Engine. If you must determine the length of a BLOB file, use the Transact-SQL DATALENGTH() function to determine the size of the BLOB if it is closed. DATALENGTH() does not open the BLOB file to determine its size.  
  
-   If an application uses Message Block1 (SMB1) protocol, FILESTREAM BLOB data should be read in 60-KB multiples to optimize performance.  
  
## Related content

- [Avoid conflicts with database operations in FILESTREAM applications](<avoid_conflicts_with_database_operations_in_f.md>)
- [Access FILESTREAM Data with OpenSqlFilestream](<access_filestream_data_with_opensqlfilestream.md>)
- [Binary Large Object (Blob) Data (SQL Server)](<binary_large_object_blob_data_sql_server.md>)
- [Make Partial Updates to FILESTREAM Data](<make_partial_updates_to_filestream_data.md>)
