---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/remote_blob_store_rbs_sql_server"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/remote-blob-store-rbs-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Remote Blob Store (RBS) (SQL Server)

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/blob/remote-blob-store-rbs-sql-server)

<!-- explainer:start -->
> **From Microsoft Learn** - SQL Server Remote BLOB Store (RBS) stores binary large objects in commodity storage instead of on the main database server. Learn about this add-on component.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/remote-blob-store-rbs-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/blob/remote-blob-store-rbs-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  SQL Server Remote BLOB Store (RBS) is an optional add-on component that lets database administrators store binary large objects in commodity storage solutions instead of directly on the main database server.  
  
 RBS is included on the SQL Server installation media, but is not installed by the SQL Server Setup program. Search for RBS.msi on the installation media to locate the setup file.

 If you do not have SQL Server installation media, you can download RBS at one of the following locations:

| SQL Server version | RBS download location |
|:---|:---|
| SQL Server 2016 (13.x) | [SQL Server 2016 (13.x) SP2 Feature Pack](https://www.microsoft.com/download/details.aspx?id=56833) |
| SQL Server 2017 (14.x) | [SQL Server 2017 (14.x) Feature Pack](https://www.microsoft.com/download/details.aspx?id=55992) |
| SQL Server 2019 (15.x) | [SQL Server 2019 (15.x) RBS download page](https://go.microsoft.com/fwlink/?linkid=2109005) |

## Sections (read in order)

1. [Why RBS?](<01_Why_RBS.md>)
2. [RBS Requirements](<02_RBS_Requirements.md>)
3. [RBS Security](<03_RBS_Security.md>)
4. [Key rotation script](<04_Key_rotation_script.md>)
