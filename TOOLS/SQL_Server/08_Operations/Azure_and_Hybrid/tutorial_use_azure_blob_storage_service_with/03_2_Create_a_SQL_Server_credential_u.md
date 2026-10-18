---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/03_2_Create_a_SQL_Server_credential_u"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Use Azure Blob Storage with SQL Server - 2 - Create a SQL Server credential using a shared access signature

[← 1 - Create stored access policy and shared access storage](<02_1_Create_stored_access_policy_and.md>) · [3 - Database BACKUP to URL →](<04_3_Database_BACKUP_to_URL.md>) · section 3/11 of [Tutorial: Use Azure Blob Storage with SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Tutorial: Use Azure Blob Storage with SQL Server
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this section, you create a credential to store the security information, which is used by SQL Server to write to and read from the Azure Blob Storage container that you created in the previous step.

A SQL Server credential is an object that is used to store authentication information required to connect to a resource outside of SQL Server. The credential stores the URI path of the Azure Blob Storage container and the shared access signature for this container.

To create a SQL Server credential, follow these steps:

1. Launch SSMS.

1. Open a new query window and connect to the SQL Server instance of the database engine in your on-premises environment.

1. In the new query window, paste the `CREATE CREDENTIAL` statement with the shared access signature from section 1 and execute that script.

   The script looks like the following code.

   ```sql
   /* Example:
         USE master
         CREATE CREDENTIAL [https://msfttutorial.blob.core.windows.net/containername]
         WITH IDENTITY='SHARED ACCESS SIGNATURE'
         , SECRET = 'sharedaccesssignature'
        GO */
   USE master;

   CREATE CREDENTIAL [https://<storage-account>.blob.core.windows.net/<container-name>]
   -- this name must match the container path, start with https and must not contain a forward slash at the end
       WITH IDENTITY = 'SHARED ACCESS SIGNATURE',
       -- this is a mandatory string and should not be changed
       SECRET = 'sharedaccesssignature';
       -- this is the shared access signature key that you obtained in section 1.
   GO
   ```

1. To see all available credentials, you can run the following statement in a query window connected to your instance:

   ```sql
   SELECT *
   FROM sys.credentials;
   ```

1. Open a new query window and connect to the SQL Server instance of the database engine in your Azure virtual machine.

1. In the new query window, paste the `CREATE CREDENTIAL` statement with the shared access signature from section 1 and execute that script.

1. Repeat steps 5 and 6 for any additional SQL Server instances that you wish to have access to the container.
