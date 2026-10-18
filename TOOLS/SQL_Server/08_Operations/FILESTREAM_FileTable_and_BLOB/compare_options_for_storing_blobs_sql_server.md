---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/compare_options_for_storing_blobs_sql_server"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/compare-options-for-storing-blobs-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compare Options for Storing Blobs (SQL Server)

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/blob/compare-options-for-storing-blobs-sql-server)

<!-- explainer:start -->
> **From Microsoft Learn** - SQL Server can store binary large object (blob) data used by Windows applications. Compare options in this relational database for storing unstructured data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/compare-options-for-storing-blobs-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/blob/compare-options-for-storing-blobs-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Discusses and compares the options that are available for storing files and documents in SQL Server.

## <a name="Expectations"></a> Storing Files in the Database - Benefits and Expectations

A large percentage of enterprise data is unstructured in nature, and is typically stored as files and documents in file systems. Most of this data is produced, managed, and consumed by applications that access the files through Windows APIs. Enterprises typically keep this data in the file system, while storing the related metadata for the files in a relational database.

Integrating unstructured data into the relational database provides the following benefits:

- Integrated storage and data management capabilities such as backup.
- Integrated services such as full-text search and semantic search over data and metadata.
- Ease of administration and policy management over the unstructured data.

Generally it has been inconvenient to store unstructured data in a relational database. It has been impractical to rewrite established applications (such as Microsoft Word or Adobe Reader) to interact through relational database APIs. These applications expect the data to be accessible through Windows APIs. The applications have the following expectations:

- Windows applications are not aware of database transactions and do not require them.
- Windows applications require compatibility with file system APIs for file and directory data.

Many years ago, SQL Server did not offer any variety of ways to store unstructured data in a relational database. But nowadays it does offer ways to store unstructured data.

## <a name="Filestream"></a> FILESTREAM

SQL Server already has the FILESTREAM feature. The FILESTREAM feature provides efficient storage, management, and streaming of unstructured data stored as files on the file system. However, a FILESTREAM solution requires custom programming, and does not satisfy the requirement for full Windows application compatibility described above.

## <a name="FileTables"></a> FileTables

The FileTable feature builds on top of existing FILESTREAM capabilities. The FileTable feature enables enterprise customers to store unstructured file data, and directory hierarchies, in a SQL Server database. The feature addresses the requirements for non-transactional access and Windows application compatibility for file-based data.

## <a name="CompareFileTable"></a> Comparing FILESTREAM and FileTable

|Feature|File Server and Database Solution|FILESTREAM Solution|FileTable Solution|
|:------|:--------------------------------|:------------------|:-----------------|
|**Single story for management tasks**|No|Yes|**Yes**|
|**Single set of services**: search, reporting, querying, and so forth|No|Yes|**Yes**|
|**Integrated security model**|No|Yes|**Yes**|
|**In-place updates of FILESTREAM data**|Yes|No|**Yes**|
|**File and directory hierarchy maintained in the database**|No|No|**Yes**|
|**Windows application compatibility**|Yes|No|**Yes**|
|**Relational access to file attributes**|No|No|**Yes**|

## <a name="CompareRBS"></a> Comparing FILESTREAM and Remote BLOB Store (RBS)

Another option for storing unstructured data involves a Remote BLOB Store (RBS). For more information, see [Remote Blob Store (RBS) (SQL Server)](<remote_blob_store_rbs_sql_server/_index.md>).

## <a name="more"></a> More Information

[FILESTREAM &#40;SQL Server&#41;](<filestream_sql_server/_index.md>)  
[FileTables &#40;SQL Server&#41;](<filetables_sql_server.md>)  
[Remote Blob Store &#40;RBS&#41; &#40;SQL Server&#41;](<remote_blob_store_rbs_sql_server/_index.md>)
