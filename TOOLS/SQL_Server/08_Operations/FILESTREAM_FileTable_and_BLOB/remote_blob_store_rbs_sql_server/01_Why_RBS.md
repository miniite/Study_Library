---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/remote_blob_store_rbs_sql_server/01_Why_RBS"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/remote-blob-store-rbs-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Remote Blob Store (RBS) (SQL Server) - Why RBS?

[← overview](<_index.md>) · [RBS Requirements →](<02_RBS_Requirements.md>) · section 1/4 of [Remote Blob Store (RBS) (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - SQL Server Remote BLOB Store (RBS) stores binary large objects in commodity storage instead of on the main database server. Learn about this add-on component.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/remote-blob-store-rbs-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/blob/remote-blob-store-rbs-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Optimized database storage and performance  
 Storing BLOBs in the database can consume large amounts of file space and expensive server resources. RBS transfers the BLOBs to a dedicated storage solution you choose and stores references to the BLOBs in the database. This frees server storage for structured data, and frees server resources for database operations.  
  
### Efficient BLOB management  
 Several RBS features support stored BLOBs management:  
  
-   BLOBS are managed with ACID (atomic, consistent, isolatable, durable) transactions.  
  
-   BLOBs are organized into collections.  
  
-   Garbage collection, consistency checking, and other maintenance functions are included.  
  
### Standardized API  
 RBS defines a set of APIs that provide a standardized programming model for applications to access and modify any BLOB store. Each BLOB store can specify its own provider library which plugs into the RBS client library and specifies how BLOBs are stored and accessed.  
  
 A number of third-party storage solution vendors have developed RBS providers that conform to these standard APIs and support BLOB storage on various storage platforms.
