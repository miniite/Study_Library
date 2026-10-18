---
id: "TOOLS/SQL_Server/08_Operations/High_Availability/remote_blob_store_rbs_and_always_on_availabil"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/High_Availability"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/remote-blob-store-rbs-and-always-on-availability-groups-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Remote Blob Store (RBS) with Always On availability groups

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/remote-blob-store-rbs-and-always-on-availability-groups-sql-server)

<!-- explainer:start -->
> **From Microsoft Learn** - A description of how to use the Remote Blob Store (RBS) with databases that are part of an Always On availability group.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/remote-blob-store-rbs-and-always-on-availability-groups-sql-server](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/remote-blob-store-rbs-and-always-on-availability-groups-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  Always On availability groups can provide a high-availability and disaster recovery solution for SQL Server[Remote Blob Store (RBS)](<../FILESTREAM_FileTable_and_BLOB/remote_blob_store_rbs_sql_server/_index.md>) BLOB objects (blobs). Always On availability groups protects any RBS metadata and schemas stored in an availability database by replicating them to the secondary replicas. This is the SharePoint Content Database. Generally speaking, SQL Server stores this RBS metadata independently from the blob.  
  
 The protection for RBS BLOB data depends on the BLOB Store Location, as follows:  
  
|BLOB Store Location|Can Availability Groups Protect This BLOB Data?|  
|-------------------------|-----------------------------------------------------|  
|The same database that contains the RBS metadata  (stored using a RBS remote FILESTREAM provider)|Yes|  
|Another database in the same instance of SQL Server (stored using a RBS remote FILESTREAM provider)|Yes<br /><br /> We recommend that you put this database in the same availability group as the database that contains the RBS metadata.|  
|Another database in a different instance of SQL Server (stored using a RBS remote FILESTREAM provider)|Yes<br /><br /> This database must be in a separate availability group.|  
|A third-party BLOB store|No<br /><br /> To protect this BLOB data, use the high-availability mechanisms of the BLOB store provider.|  
  
##  <a name="Limitations"></a> Limitations  
  
-   RBS maintainers need to be targeted on the primary replica.  
  
##  <a name="Recommendations"></a> Recommendations  
  
-   Use an availability group listener. For more information, see [Availability Group Listeners, Client Connectivity, and Application Failover &#40;SQL Server&#41;](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/listeners-client-connectivity-application-failover).  
  
## Related content

- [Maintaining Remote BLOB Store](https://msdn.microsoft.com/library/gg316773\(SQL.105\).aspx)
- [Running RBS Maintainer](https://learn.microsoft.com/en-us/archive/blogs/sqlrbs/running-rbs-maintainer)
- [Configure Remote BLOB Storage (RBS) with the FILESTREAM provider (SharePoint 2010)](https://learn.microsoft.com/en-us/archive/blogs/mvpawardprogram/configure-remote-blob-storage-rbs-with-the-filestream-provider-sharepoint-2010)
- [Driver and client connectivity support for availability groups](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/always-on-client-connectivity-sql-server)
- [Remote Blob Store (RBS) (SQL Server)](<../FILESTREAM_FileTable_and_BLOB/remote_blob_store_rbs_sql_server/_index.md>)
