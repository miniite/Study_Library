---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/remote_blob_store_rbs_sql_server/02_RBS_Requirements"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/remote-blob-store-rbs-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Remote Blob Store (RBS) (SQL Server) - RBS Requirements

[← Why RBS?](<01_Why_RBS.md>) · [RBS Security →](<03_RBS_Security.md>) · section 2/4 of [Remote Blob Store (RBS) (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - SQL Server Remote BLOB Store (RBS) stores binary large objects in commodity storage instead of on the main database server. Learn about this add-on component.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/remote-blob-store-rbs-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/blob/remote-blob-store-rbs-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- RBS requires SQL Server Enterprise for the main database server in which the BLOB metadata is stored.  However, if you use the supplied FILESTREAM provider, you can store the BLOBs themselves on SQL Server Standard. To connect to SQL Server, RBS requires at least ODBC driver version 11 for SQL Server 2014 (12.x) and ODBC Driver version 13 for SQL Server 2016 (13.x). Drivers are available at [Download ODBC Driver for SQL Server](https://learn.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server).    
  
 RBS includes a FILESTREAM provider that lets you use RBS to store BLOBs on an instance of SQL Server. If you want use RBS to store BLOBs in a different storage solution, you have to use a third party RBS provider developed for that storage solution, or develop a custom RBS provider using the RBS API.
