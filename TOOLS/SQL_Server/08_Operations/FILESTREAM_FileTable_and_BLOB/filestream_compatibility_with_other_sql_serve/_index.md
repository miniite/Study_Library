---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/filestream_compatibility_with_other_sql_serve"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-compatibility-with-other-sql-server-features"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILESTREAM compatibility with other SQL Server features

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-compatibility-with-other-sql-server-features)

<!-- explainer:start -->
> **From Microsoft Learn** - FILESTREAM stores data in the file system. Read about guidelines, limitations, and tips to keep in mind when using FILESTREAM with various SQL Server features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-compatibility-with-other-sql-server-features](https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-compatibility-with-other-sql-server-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  Because FILESTREAM data is in the file system, this topic provides some considerations, guidelines, and limitations for using FILESTREAM with the following features in SQL Server:  
  
-   [SQL Server Integration Services (SSIS)](#ssis)  
  
-   [Distributed Queries and Linked Servers](#distqueries)  
  
-   [Encryption](#encryption)  
  
-   [Database Snapshots](#DatabaseSnapshot)  
  
-   [Replication](#Replication)  
  
-   [Log Shipping](#LogShipping)  
  
-   [Database Mirroring](#DatabaseMirroring)  
  
-   [Full-Text Indexing](#FullText)  
  
-   [Failover Clustering](#FailoverClustering)  
  
-   [SQL Server Express](#SQLServerExpress)  
  
-   [Contained Databases](#contained)

## Sections (read in order)

1. [SQL Server Integration Services (SSIS)](<01_SQL_Server_Integration_Services_SS.md>)
2. [Replication](<02_Replication.md>)
3. [Full-Text Indexing](<03_Full_Text_Indexing.md>)
