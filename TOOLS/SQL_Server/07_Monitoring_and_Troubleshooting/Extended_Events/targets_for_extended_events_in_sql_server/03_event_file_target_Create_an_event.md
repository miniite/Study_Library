---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/targets_for_extended_events_in_sql_server/03_event_file_target_Create_an_event"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extended Events targets - event_file target - Create an event session with event_file target in Azure Storage

[← event_file target - Create an event session with event_file target in the local file system](<02_event_file_target_Create_an_event.md>) · [event_file target - Troubleshoot event sessions with event_file target in Azure Storage →](<04_event_file_target_Troubleshoot_eve.md>) · section 3/10 of [Extended Events targets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - This article explains different targets for Extended Events sessions. Learn about target abilities in gathering and reporting data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For a detailed description of how to create a storage account in Azure Storage, see [Create a storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create). You can create a storage account using Azure portal, PowerShell, Azure SQL, an ARM template, or a Bicep template. Use an account that:

- Is a `Standard general-purpose v2` account.
- Uses the `Hot` [blob access tier](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview).
- If using SQL Server in Azure Virtual Machine (Azure VM), the storage account should be in the same Azure region as your Azure VM.
- Doesn't have the [hierarchical namespace](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-namespace) enabled.

Next, [create a container](https://learn.microsoft.com/en-us/azure/storage/blobs/blob-containers-portal#create-a-container) in this storage account using Azure portal. You can also create a container [using PowerShell](https://learn.microsoft.com/en-us/azure/storage/blobs/blob-containers-powershell#create-a-container), or [using Azure CLI](https://learn.microsoft.com/en-us/azure/storage/blobs/blob-containers-cli#create-a-container).

Note the names of the *storage account* and *container* you created. You use them in the following steps.

To read and write event data, the database engine requires specific access. You grant this access differently depending on your choice of authentication type: [managed identity](#grant-access-using-managed-identity) or [secret-based authentication with a shared access signature (SAS) token](#grant-access-using-a-sas-token).

To authenticate to Azure Storage, the database engine requires a [server-scoped credential or database-scoped credential](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/credentials-database-engine), which tells it what kind of authentication to use, and provides a secret for secret-based authentication. Creating this credential requires the `CONTROL` database permission.

For SQL Server and Azure SQL Managed Instance, this permission is required in the `master` database. By default, the permission is held by the members of the `db_owner` database role in `master`, and by the members of the `sysadmin` server role on the instance. For Azure SQL Database and SQL database in Fabric, this permission is held by the database owner (`dbo`), by the members of the `db_owner` database role, and by the administrator of the logical server.

Once a credential is created, the remaining steps to create an event session don't require the `CONTROL` permission. See [Permissions](<../extended_events/06_Permissions.md#permissions>) for the specific permissions needed.

#### Grant access using managed identity

If using managed identity with Microsoft Entra authentication, you assign the **Storage Blob Data Contributor** RBAC role for the container to the managed identity used by the database engine. For more information, see the following based on the SQL platform:

- The [managed identity of the Azure SQL Database logical server](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-azure-ad-user-assigned-managed-identity?view=azuresql-db&preserve-view=true).
- The [managed identity of the Azure SQL managed instance](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-azure-ad-user-assigned-managed-identity?view=azuresql-mi&preserve-view=true).
- The [managed identity of the Azure VM hosting your SQL Server instance](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/configure-azure-ad-authentication-for-sql-vm?view=azuresql-vm&preserve-view=true). For more information, see [How managed identities for Azure resources work with Azure virtual machines](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/how-managed-identities-work-vm).
- The [managed identity of the Arc-enabled SQL Server instance](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/managed-identity).

Once the RBAC role assignment is in place, use the following steps:

1. Create a credential using T-SQL.

   Before executing the following T-SQL batch, make the following change:

   - In all three occurrences of `https://<storage-account-name>.blob.core.windows.net/<container-name>`, replace `<storage-account-name>` with the name of your storage account, and replace `<container-name>` with the name of your container. Make sure that there's no trailing slash at the end of the URL.

   **Create a server-scoped credential**: (Applies to SQL Server, Azure SQL Managed Instance)

   Using a client tool such as SSMS, open a new query window, connect to `master` database on the instance where you want to create the event session, and paste the following T-SQL batch.

   ```sql
   /* The name of the credential must match the URL of the blob container. */
   IF EXISTS (SELECT 1
              FROM sys.credentials
              WHERE name = 'https://<storage-account-name>.blob.core.windows.net/<container-name>')
       DROP CREDENTIAL
           [https://<storage-account-name>.blob.core.windows.net/<container-name>];

   /* When using managed identity, the credential does not contain a secret */
   CREATE CREDENTIAL
       [https://<storage-account-name>.blob.core.windows.net/<container-name>]
       WITH IDENTITY = 'MANAGED IDENTITY';
   ```

   **Create a database-scoped credential**: (Applies to Azure SQL Database, Azure SQL Managed Instance, SQL database in Fabric)

   Using a client tool such as SSMS, open a new query window, connect to user database where you create the event session, and paste the following T-SQL batch. Make sure you're connected to your user database, and not to the `master` database.

   ```sql
   /* The name of the credential must match the URL of the blob container. */
   IF EXISTS (SELECT 1
              FROM sys.database_credentials
              WHERE name = 'https://<storage-account-name>.blob.core.windows.net/<container-name>')
       DROP DATABASE SCOPED CREDENTIAL
           [https://<storage-account-name>.blob.core.windows.net/<container-name>];

   /* When using managed identity, the credential does not contain a secret */
   CREATE DATABASE SCOPED CREDENTIAL
       [https://<storage-account-name>.blob.core.windows.net/<container-name>]
       WITH IDENTITY = 'MANAGED IDENTITY';
   ```

1. Then, follow the steps to [create an event session in SSMS with event_file target in Azure Storage](#create-an-event-session-in-ssms-with-event_file-target-in-azure-storage).

<a id="grant-access-using-a-sas-token"></a>

#### Grant access using a shared access signature (SAS) token

If using **secret-based authentication**, you create a [shared access signature (SAS) token](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview#sas-token) for the container. To use this authentication type, the **Allow storage account key access** option must be enabled for the storage account. For more information, see [Prevent Shared Key authorization for an Azure Storage account](https://learn.microsoft.com/en-us/azure/storage/common/shared-key-authorization-prevent).

1. In the Azure portal, navigate to the storage account and container that you created. Select the container, and navigate to **Settings > Shared access tokens**.

   The SAS token must satisfy the following requirements:

   - **Permissions** set to `Read`, `Write`, `Delete`, `List`.
   - The **Start** time and **Expiry** time must encompass the lifetime of the event session. The SAS token you create only works within this time interval.
   - For Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric, the SAS token must have no IP address restrictions.

   Select the **Generate SAS token and URL** button. The SAS token is in the **Blob SAS token** box. You can copy it to use in the next step.

   > **Important**
   > The SAS token provides read and write access to this container. Treat it as you would treat a password or any other secret.

   ![Screenshot of the Shared Access Tokens screen for an Azure Storage container, with a generated SAS token for an example container.](<../../../_media/create_shared_access_signature_token_b11b30.png>)

1. Create a credential to store the SAS token using T-SQL.

   Before executing the following T-SQL batch, make these changes:

   - If creating a server-scoped credential and using the `CREATE MASTER KEY` statement, replace `<password>` with an strong password that protects the master key. For more information, see [CREATE MASTER KEY](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-master-key-transact-sql).

   - In all three occurrences of `https://<storage-account-name>.blob.core.windows.net/<container-name>`, replace `<storage-account-name>` with the name of your storage account, and replace `<container-name>` with the name of your container.

   - In the `SECRET` clause, replace `<sas-token>` with the SAS token you copied in the previous step.

   **Create a server-scoped credential**: (Applies to SQL Server, Azure SQL Managed Instance)

   Using a client tool such as SSMS, open a new query window, connect it to the `master` database on the instance where you create the event session, and paste the following T-SQL batch.

   ```sql
   /* Create a master key to protect the secret of the credential */
   IF NOT EXISTS (SELECT 1
                  FROM sys.symmetric_keys
                  WHERE name = '##MS_DatabaseMasterKey##')
       CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<password>'

   /* The name of the credential must match the URL of the blob container. */;
   IF EXISTS (SELECT 1
              FROM sys.credentials
              WHERE name = 'https://<storage-account-name>.blob.core.windows.net/<container-name>')
       DROP CREDENTIAL
           [https://<storage-account-name>.blob.core.windows.net/<container-name>];

   /* The secret is the SAS token for the container. */
   CREATE CREDENTIAL
       [https://<storage-account-name>.blob.core.windows.net/<container-name>]
   WITH IDENTITY = 'SHARED ACCESS SIGNATURE',
       SECRET = '<sas-token>';
   ```

   **Create a database-scoped credential**: (Applies to Azure SQL Database, Azure SQL Managed Instance, SQL database in Fabric)

   Using a client tool such as SSMS, open a new query window, connect to the database where you create the event session, and paste the following T-SQL batch. Make sure you're connected to your user database, and not to the `master` database.

   ```sql
   /* The name of the credential must match the URL of the blob container. */
   IF EXISTS (SELECT 1
              FROM sys.database_credentials
              WHERE name = 'https://<storage-account-name>.blob.core.windows.net/<container-name>')
       DROP DATABASE SCOPED CREDENTIAL
           [https://<storage-account-name>.blob.core.windows.net/<container-name>];

   /* The secret is the SAS token for the container. */
   CREATE DATABASE SCOPED CREDENTIAL
       [https://<storage-account-name>.blob.core.windows.net/<container-name>]
   WITH IDENTITY = 'SHARED ACCESS SIGNATURE',
       SECRET = '<sas-token>';
   ```

1. Then, follow the steps in the next section to [create an event session in SSMS with event_file target in Azure Storage](#create-an-event-session-in-ssms-with-event_file-target-in-azure-storage).

<a id="create-event-session-with-event_file-target"></a>

#### Create an event session in SSMS with event_file target in Azure Storage

Once the credential providing access to the storage container is created, you can create the event session. Unlike creating the credential, creating an event session doesn't require the `CONTROL` permission. Once the credential is created, you can create event sessions even if you have more restricted permissions. See [Permissions](<../extended_events/06_Permissions.md#permissions>) for the specific permissions needed.

To create a new event session in SSMS:

1. For SQL Server and Azure SQL Managed Instance, expand the **Extended Events** node under the **Management** folder. For Azure SQL Database and SQL database in Fabric, expand the **Extended Events** node under the database.

1. Right-click on the **Sessions** folder, and select **New Session...**.

1. On the **General** page, enter a name for the session, which is `example-session` for the following code sample.

1. On the **Events** page, select one or more events to add to the session. For example, you can select the `sql_batch_starting` event.

1. On the **Data Storage** page, select `event_file` as the target type. Paste the URL of the storage container in the **Storage URL** box. Type a forward slash (`/`) at the end of this URL, followed by the file (blob) name. For example, `https://<storage-account-name>.blob.core.windows.net/<container-name>/example-session.xel`.

1. Now that the session is configured, you can optionally select the **Script** button to create a T-SQL script of the session, to save it for later.

1. Select **OK** to create the session.

1. In Object Explorer, expand the **Sessions** folder to see the event session you created. By default, the session isn't started when it's created. To start the session, right-click on the session name, and select **Start Session**. You can later stop it by selecting **Stop Session** once the session is running.

As T-SQL batches are executed, the session writes the `sql_batch_starting` events to the `example-session.xel` blob in the storage container.

> **Note**
> For SQL Managed Instance, instead of pasting the storage container URL on the **Data storage** page, use the **Script** button to create a T-SQL script of the session. Specify the container URL as the value for the `filename` argument and execute the script to create the session.

#### Create an event session with event_file target in Azure Storage in T-SQL

Here's an example of the `CREATE EVENT SESSION` with an `ADD TARGET` clause that adds an Azure Storage-based `event_file` target.

```sql
CREATE EVENT SESSION [example-session]
ON SERVER
ADD EVENT sqlserver.sql_batch_starting
ADD TARGET package0.event_file
(
    SET filename = N'https://<storage-account-name>.blob.core.windows.net/<container-name>/example-session.xel'
);
```

To use this example in Azure SQL Database or SQL database in Fabric, replace `ON SERVER` with `ON DATABASE`.

Here's a similar example for in Azure SQL Database or SQL database in Fabric that limits the size of each blob in Azure Storage to approximately 6 megabytes, and limits the number of the most recent files retained by the session to 3.

```sql
CREATE EVENT SESSION [example-session-with-rollover]
ON DATABASE
ADD EVENT sqlserver.lock_acquired
ADD TARGET package0.event_file
(
    SET
    filename = N'https://<storage-account-name>.blob.core.windows.net/<container-name>/example-session-with-rollover.xel',
    max_file_size = 6,
    max_rollover_files = 3
);
```
