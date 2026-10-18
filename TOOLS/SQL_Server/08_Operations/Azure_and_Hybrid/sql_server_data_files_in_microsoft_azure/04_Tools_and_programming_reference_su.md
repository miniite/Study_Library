---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/sql_server_data_files_in_microsoft_azure/04_Tools_and_programming_reference_su"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/databases/sql-server-data-files-in-microsoft-azure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server data files in Microsoft Azure - Tools and programming reference support

[← Concepts and Requirements](<03_Concepts_and_Requirements.md>) · [Troubleshoot for SQL Server Data Files in Microsoft Azure →](<05_Troubleshoot_for_SQL_Server_Data_F.md>) · section 4/5 of [SQL Server data files in Microsoft Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Discover concepts and considerations that are central to storing SQL Server data files in Microsoft Azure Storage and some advantages of using Azure Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/databases/sql-server-data-files-in-microsoft-azure](https://learn.microsoft.com/en-us/sql/relational-databases/databases/sql-server-data-files-in-microsoft-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes which tools and programming reference libraries can be used when storing SQL Server data files in Azure Storage.  

### PowerShell support

 Use PowerShell cmdlets to store SQL Server data files in Blob storage service by referencing a Blob storage URL path instead of a file path. Access blobs using the following URL format: `https://storageaccount.blob.core.windows.net/<container>/<blob>`.  

### SQL Server object and performance counters support

Starting with SQL Server 2014, a new SQL Server object has been added to be used with SQL Server Data Files in Azure Storage feature. The new SQL Server object is called as [SQL Server, HTTP_STORAGE_OBJECT](https://learn.microsoft.com/en-us/sql/relational-databases/performance-monitor/sql-server-http-storage-object) and it can be used by System Monitor to monitor activity when running SQL Server with Azure Storage.  

### SQL Server Management Studio support

 SQL Server Management Studio allows you to use this feature via several dialog windows. For example, `https://teststorageaccnt.blob.core.windows.net/testcontainer/` represents the URL path of a storage container. You can see this **Path** in several dialog windows, such as **New Database**, **Attach Database**, and **Restore Database**. For more information, see [Tutorial: Use Azure Blob Storage with SQL Server databases](<../tutorial_use_azure_blob_storage_service_with/_index.md>).  

### SQL Server Management Objects (SMO) support

 When using the SQL Server Data Files in Azure feature, all SQL Server Management Objects (SMO) are supported. If an SMO object requires a file path, use the BLOB URL format instead of a local file path, such as `https://teststorageaccnt.blob.core.windows.net/testcontainer/`. For more information about SQL Server Management Objects (SMO), see [SQL Server Management Objects (SMO) Programming Guide](https://learn.microsoft.com/en-us/sql/relational-databases/server-management-objects-smo/sql-server-management-objects-smo-programming-guide) in SQL Server Books Online.  

### Transact-SQL support

 The addition of this feature has introduced the following change in the Transact-SQL surface area:

- A new **int** column, `credential_id`, in the `sys.master_files` system view. The `credential_id` column is used to enable Azure Storage data files to be cross-referenced back to `sys.credentials` for the credentials created for them. You can use it for troubleshooting, such as a credential cannot be deleted when there is a database file using it.
