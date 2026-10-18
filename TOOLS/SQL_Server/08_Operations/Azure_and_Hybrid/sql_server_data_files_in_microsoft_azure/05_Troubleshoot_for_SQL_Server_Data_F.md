---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/sql_server_data_files_in_microsoft_azure/05_Troubleshoot_for_SQL_Server_Data_F"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/databases/sql-server-data-files-in-microsoft-azure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server data files in Microsoft Azure - Troubleshoot for SQL Server Data Files in Microsoft Azure

[← Tools and programming reference support](<04_Tools_and_programming_reference_su.md>) · [overview ↑](<_index.md>) · section 5/5 of [SQL Server data files in Microsoft Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Discover concepts and considerations that are central to storing SQL Server data files in Microsoft Azure Storage and some advantages of using Azure Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/databases/sql-server-data-files-in-microsoft-azure](https://learn.microsoft.com/en-us/sql/relational-databases/databases/sql-server-data-files-in-microsoft-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To avoid errors due to unsupported features or limitations, first review [Limitations](#bkmk_Limitations).

> **Note**
> **Need step-by-step guidance?** Many common issues can be avoided by following the correct setup procedures. See our [Tutorial: Use Azure Blob Storage with SQL Server databases](<../tutorial_use_azure_blob_storage_service_with/_index.md>) for detailed implementation steps.  

 The list of errors that you might get when using the SQL Server Data Files in Azure Storage feature are as follows.  

 **Authentication errors**  

- *Cannot drop the credential '%.\*ls' because it is used by an active database file.*   
    Resolution: You may see this error when you try to drop a credential that is still being used by an active database file in Azure Storage. To drop the credential, first you must delete the associated blob that has this database file. To delete a blob that has an active lease, you must first release the lease.  

- *Shared Access Signature has not been created on the container correctly.*   
     Resolution: Make sure that you have created a Shared Access Signature on the container correctly. Review the instructions given in Lesson 2 in [Tutorial: Use Azure Blob Storage with SQL Server databases](<../tutorial_use_azure_blob_storage_service_with/03_2_Create_a_SQL_Server_credential_u.md#2---create-a-sql-server-credential-using-a-shared-access-signature>).  

- *SQL Server credential has not been not created correctly.*   
    Resolution: Make sure that you have used 'Shared Access Signature' for the **Identity** field and created a secret correctly. Review the instructions given in Lesson 3 in [Tutorial: Use Azure Blob Storage with SQL Server databases](<../tutorial_use_azure_blob_storage_service_with/04_3_Database_BACKUP_to_URL.md#3---database-backup-to-url>).  

**Lease blob errors:**  

- Error when trying to start SQL Server after another instance using the same blob files has crashed. Resolution: During normal operation, SQL Server uses temporary leases to reserve blobs for storage with a renewal of each blob lease every 45 to 60 seconds. If a server crashes and another instance of SQL Server configured to use the same blobs is started, the new instance will wait up to 60 seconds for the existing lease on the blob to expire. If you want to attach the database to another instance and you cannot wait for the lease to expire within 60 seconds, you can explicitly release the lease on the blob to avoid any failures in attach operations.  

**Database errors**  

**Errors when creating a database**
Resolution: Review the instructions given in Lesson 4 in [Tutorial: Use Microsoft Azure Blob Storage with SQL Server databases](<../tutorial_use_azure_blob_storage_service_with/05_4_Restore_database_to_virtual_mach.md#4---restore-database-to-virtual-machine-from-url>).  

**Errors when running the Alter statement** 
Resolution: Make sure to execute the Alter Database statement when the database is online. When copying the data files to Azure Storage, always create a page blob not a block blob. Otherwise, ALTER Database will fail. Review the instructions given in Lesson 7 in [Tutorial: Use Microsoft Azure Blob Storage with SQL Server databases](<../tutorial_use_azure_blob_storage_service_with/_index.md>).  

**Error code - 5120 Unable to open the physical file "%.\*ls". Operating system error %d: "%ls"**   

Resolution: This feature does not support more than one SQL Server instance accessing the same database files in Azure Storage at the same time. If InstanceA is online with an active database file and if InstanceB is started, and it also has a database which points to the same data file, the second instance will fail to start the database with an error code `5120 Unable to open the physical file "%.\*ls". Operating system error %d: "%ls"`.  

To resolve this issue, first determine if you need ServerA to access the database file in Azure Storage or not. If not, remove any connection between InstanceA and the database files in Azure Storage. To do this, follow these steps:  

1. Set the file path of InstanceA to a local folder by using the ALTER Database statement.  

1. Set the database offline in InstanceA.  

1. Then, copy database files from Azure Storage to the local folder in InstanceA. This ensures that InstanceA still has a copy of the database locally.  

1. Set the database online.

**Error code 833 - I/O requests taking longer than 15 seconds to complete** 

   This error indicates the storage system is unable to meet the demands of the SQL Server workload. Either decrease IO activity from the application layer, or increase throughput capability on the storage layer. To learn more, see [Error 833](https://learn.microsoft.com/en-us/sql/relational-databases/errors-events/mssqlserver-833-database-engine-error). If performance problems persist, consider moving files to a different storage tier such as Premium or UltraSSD. For SQL Server on Azure VMs, see [optimizing storage performance](https://learn.microsoft.com/en-us/azure/virtual-machines/premium-storage-performance).

## Related content

- [Tutorial: Use Azure Blob Storage with SQL Server](<../tutorial_use_azure_blob_storage_service_with/_index.md>)
- [Create a database](https://learn.microsoft.com/en-us/sql/relational-databases/databases/create-a-database)
- [File-snapshot backups for database files in Azure](<../../Backup_and_Restore/file_snapshot_backups_for_database_files_in_a/_index.md>)
