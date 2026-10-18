---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/filestream_compatibility_with_other_sql_serve/02_Replication"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-compatibility-with-other-sql-server-features"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILESTREAM compatibility with other SQL Server features - Replication

[← SQL Server Integration Services (SSIS)](<01_SQL_Server_Integration_Services_SS.md>) · [Full-Text Indexing →](<03_Full_Text_Indexing.md>) · section 2/3 of [FILESTREAM compatibility with other SQL Server features](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - FILESTREAM stores data in the file system. Read about guidelines, limitations, and tips to keep in mind when using FILESTREAM with various SQL Server features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-compatibility-with-other-sql-server-features](https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-compatibility-with-other-sql-server-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A **varbinary(max)** column that has the FILESTREAM attribute enabled at the Publisher can be replicated to a Subscriber with or without the FILESTREAM attribute. To specify the way in which the column is replicated, use the **Article Properties - \<Article>** dialog box or the @schema_option parameter of [sp_addarticle](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-addarticle-transact-sql) or [sp_addmergearticle](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_addmergearticle_transact_sql/_index.md>). Data that is replicated to a **varbinary(max)** column that does not have the FILESTREAM attribute must not exceed the 2-GB limit for that data type; otherwise, a run-time error is generated. We recommend that you replicate the FILESTREAM attribute, unless you are replicating data to SQL Server 2005 (9.x). Replicating tables that have FILESTREAM columns to SQL Server 2000 (8.x) Subscribers is not supported, regardless of the schema option that is specified.  
  
> **Note**
>  Replicating large data values from SQL Server to SQL Server 2005 (9.x) Subscribers is limited to a maximum of 256 MB data values. For more information, see [Maximum Capacity Specifications](https://learn.microsoft.com/en-us/sql/sql-server/maximum-capacity-specifications-for-sql-server).  
  
### Considerations for Transactional Replication  
 If you use FILESTREAM columns in tables that are published for transactional replication, note the following considerations:  
  
-   If any tables include columns that have the FILESTREAM attribute, you cannot use values of *database snapshot* or *database snapshot character* for the @sync_method property of [sp_addpublication](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-addpublication-transact-sql).  
  
-   The max text repl size option specifies the maximum amount of data that can be inserted into a column that is published for replication. This option can be used to control the size of FILESTREAM data that is replicated.  
  
-   If you specify the schema option to replicate the FILESTREAM attribute, but you filter out the **uniqueidentifier** column that FILESTREAM requires or you specify not to replicate the UNIQUE constraint for the column, replication does not replicate the FILESTREAM attribute. The column is replicated only as a **varbinary(max)** column.  
  
### Considerations for Merge Replication  
 If you use FILESTREAM columns in tables that are published for merge replication, note the following considerations:  
  
-   Both merge replication and FILESTREAM require a column of data type **uniqueidentifier** to identify each row in a table. Merge replication automatically adds a column if the table does not have one. Merge replication requires that the column have the ROWGUIDCOL property set and a default of NEWID() or NEWSEQUENTIALID(). In addition to these requirements, FILESTREAM requires that a UNIQUE constraint be defined for the column. These requirements have the following consequences:  
  
    -   If you add a FILESTREAM column to a table that is already published for merge replication, make sure that the **uniqueidentifier** column has a UNIQUE constraint. If it does not have a UNIQUE constraint, add a named constraint to the table in the publication database. By default, merge replication will publish this schema change, and it will be applied to each subscription database.  
  
         If you add a UNIQUE constraint manually as described and you want to remove merge replication, you must first remove the UNIQUE constraint; otherwise, replication removal will fail.  
  
    -   By default, merge replication uses NEWSEQUENTIALID() because it can provide better performance than NEWID(). If you add a **uniqueidentifier** column to a table that will be published for merge replication, specify NEWSEQUENTIALID() as the default.  
  
-   Merge replication includes an optimization for replicating large object types. This optimization is controlled by the @stream_blob_columns parameter of [sp_addmergearticle](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_addmergearticle_transact_sql/_index.md>). If you set the schema option to replicate the FILESTREAM attribute, the @stream_blob_columns parameter value is set to **true**. This optimization can be overridden by using [sp_changemergearticle](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-changemergearticle-transact-sql). This stored procedure enables you to set @stream_blob_columns to **false**. If you add a FILESTREAM column to a table that is already published for merge replication, we recommend that you set the option to **true** by using sp_changemergearticle.  
  
-   Enabling the schema option for FILESTREAM after an article is created can cause replication to fail if the data in a FILESTREAM column exceeds 2 GB and there is a conflict during replication. If you expect this situation to arise, it is recommended that you drop and re-create the table article with the appropriate FILESTREAM schema option enabled at creation time.  
  
-   Merge replication can synchronize FILESTREAM data over an HTTPS connection by using [Web Synchronization](https://learn.microsoft.com/en-us/sql/relational-databases/replication/web-synchronization-for-merge-replication). This data cannot exceed the 50 MB limit for Web Synchronization; otherwise, a run-time error is generated.

## Log Shipping

[Log shipping](https://learn.microsoft.com/en-us/sql/database-engine/log-shipping/about-log-shipping-sql-server) supports FILESTREAM. Both the primary and secondary servers must be running SQL Server 2008 (10.0.x), or a later version, and have FILESTREAM enabled.

## Database Mirroring

Database mirroring does not support FILESTREAM. A FILESTREAM filegroup cannot be created on the principal server. Database mirroring cannot be configured for a database that contains FILESTREAM filegroups.
