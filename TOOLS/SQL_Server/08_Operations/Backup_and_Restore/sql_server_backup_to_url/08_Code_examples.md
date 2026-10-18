---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url/08_Code_examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server backup to URL for Azure Blob Storage - Code examples

[← Restore with SSMS](<07_Restore_with_SSMS.md>) · [overview ↑](<_index.md>) · section 8/8 of [SQL Server backup to URL for Azure Blob Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn about the concepts, requirements, and components necessary for SQL Server to use the Azure Blob Storage as a backup destination.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section contains the following examples.

- [Create a Shared Access Signature](#create-a-shared-access-signature)
- [Create a credential](#create-a-credential)
- [Perform a full database backup](#perform-a-full-database-backup)
- [Restore to a point-in-time using STOPAT](#restore-to-a-point-in-time-using-stopat)

> **Note**
> For a tutorial on using SQL Server 2016 with Azure Blob Storage, see [Tutorial: Use Azure Blob Storage with SQL Server](<../../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/_index.md>)

<a id="SAS"></a>

### Create a Shared Access Signature

The following example creates Shared Access Signatures that can be used to create a SQL Server Credential on a newly created container. The script creates a Shared Access Signature that is associated with a Stored Access Policy. For more information, see [Shared Access Signatures, Part 1: Understanding the SAS Model](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview). The script also writes the T-SQL command required to create the credential on SQL Server.

> **Note**
> The example requires Azure PowerShell. For information about installing and using Azure PowerShell, see [How to install and configure Azure PowerShell](https://learn.microsoft.com/en-us/powershell/azure/).
> These scripts were verified using Azure PowerShell 5.1.15063.

**Shared Access Signature that is associated with a Stored Access Policy**

```powershell
# Define global variables for the script
$prefixName = '<a prefix name>'  # used as the prefix for the name for various objects
$subscriptionName = '<your subscription name>'   # the name of subscription name you will use
$locationName = '<a data center location>'  # the data center region you will use
$storageAccountName = $prefixName + 'storage' # the storage account name you will create or use
$containerName = $prefixName + 'container'  # the storage container name to which you will attach the SAS policy with its SAS token
$policyName = $prefixName + 'policy' # the name of the SAS policy

# Set a variable for the name of the resource group you will create or use
$resourceGroupName = $prefixName + 'rg'

# adds an authenticated Azure account for use in the session
Connect-AzAccount

# set the tenant, subscription and environment for use in the rest of
Set-AzContext -SubscriptionName $subscriptionName

# create a new resource group - comment out this line to use an existing resource group
New-AzResourceGroup -Name $resourceGroupName -Location $locationName

# Create a new ARM storage account - comment out this line to use an existing ARM storage account
New-AzStorageAccount -Name $storageAccountName -ResourceGroupName $resourceGroupName -Type Standard_RAGRS -Location $locationName

# Get the access keys for the ARM storage account
$accountKeys = Get-AzStorageAccountKey -ResourceGroupName $resourceGroupName -Name $storageAccountName

# Create a new storage account context using an ARM storage account
$storageContext = New-AzStorageContext -StorageAccountName $storageAccountName -StorageAccountKey $accountKeys[0].value

# Creates a new container in Azure Blob Storage
$container = New-AzStorageContainer -Context $storageContext -Name $containerName
$cbc = $container.CloudBlobContainer

# Sets up a Stored Access Policy and a Shared Access Signature for the new container
$policy = New-AzStorageContainerStoredAccessPolicy -Container $containerName -Policy $policyName -Context $storageContext -ExpiryTime $(Get-Date).ToUniversalTime().AddYears(10) -Permission "rwld"
$sas = New-AzStorageContainerSASToken -Policy $policyName -Context $storageContext -Container $containerName
Write-Host 'Shared Access Signature= '$($sas.TrimStart('?'))''

# Outputs the Transact-SQL to the clipboard and to the screen to create the credential using the Shared Access Signature
Write-Host 'Credential T-SQL'
$tSql = "CREATE CREDENTIAL [{0}] WITH IDENTITY='Shared Access Signature', SECRET='{1}'" -f $cbc.Uri, $sas.TrimStart('?')
$tSql | clip
Write-Host $tSql
```

After successfully running the script, copy the `CREATE CREDENTIAL` command to a query tool, connect to an instance of SQL Server and run the command to create the credential with the Shared Access Signature.

<a id="credential"></a>

### Create a credential

The following examples create SQL Server credentials for authentication to Azure Blob Storage. Do one of the following.

1. **Using Shared Access Signature**

   If you ran the previous script to create the Shared Access Signature, copy the `CREATE CREDENTIAL` to a query editor connected to your instance of SQL Server and run the command.

   The following T-SQL is an example that creates the credential to use a Shared Access Signature.

   ```sql
   IF NOT EXISTS (SELECT *
                  FROM sys.credentials
                  WHERE name = 'https://<mystorageaccountname>.blob.core.windows.net/<mystorageaccountcontainername>')
       CREATE CREDENTIAL [https://<mystorageaccountname>.blob.core.windows.net/<mystorageaccountcontainername>]
           WITH IDENTITY = 'SHARED ACCESS SIGNATURE', SECRET = '<SAS_TOKEN>';
   ```

1. **Using storage account identity and access key**

   ```sql
   IF NOT EXISTS (SELECT *
                  FROM sys.credentials
                  WHERE name = '<mycredentialname>')
       CREATE CREDENTIAL [<mycredentialname>]
           WITH IDENTITY = '<mystorageaccountname>', SECRET = '<mystorageaccountaccesskey>';
   ```

> **Note**
> The credential is case sensitive and must match the storage account name, which requires a lowercase name.

<a id="complete"></a>

### Perform a full database backup

The following examples perform a full database backup of the `AdventureWorks2025` database to Azure Blob Storage. Use one of the following samples:

1. **To URL using Shared Access Signature**

   ```sql
   BACKUP DATABASE AdventureWorks2022
       TO URL = 'https://<mystorageaccountname>.blob.core.windows.net/<mycontainername>/AdventureWorks2022.bak';
   GO
   ```

1. **To URL using storage account identity and access key**

   ```sql
   BACKUP DATABASE AdventureWorks2022
   TO URL = 'https://<mystorageaccountname>.blob.core.windows.net/<mycontainername>/AdventureWorks2022.bak'
   WITH CREDENTIAL = '<mycredentialname>',
   COMPRESSION, STATS = 5;
   GO
   ```

<a id="PITR"></a>

### Restore to a point-in-time using STOPAT

The following example restores the `AdventureWorks2025` sample database to its state at a point in time, and shows a restore operation.

**From URL using Shared Access Signature**

```sql
RESTORE DATABASE AdventureWorks2022
    FROM URL = 'https://<mystorageaccountname>.blob.core.windows.net/<mycontainername>/AdventureWorks2022_2015_05_18_16_00_00.bak'
    WITH MOVE 'AdventureWorks2022_data' TO 'C:\Program Files\Microsoft SQL Server\<myinstancename>\MSSQL\DATA\AdventureWorks2022.mdf',
    MOVE 'AdventureWorks2022_log' TO 'C:\Program Files\Microsoft SQL Server\<myinstancename>\MSSQL\DATA\AdventureWorks2022.ldf',
    NORECOVERY, REPLACE, STATS = 5;
GO

RESTORE LOG AdventureWorks2022
    FROM URL = 'https://<mystorageaccountname>.blob.core.windows.net/<mycontainername>/AdventureWorks2022_2015_05_18_18_00_00.trn'
    WITH RECOVERY, STOPAT = 'May 18, 2015 5:35 PM';
GO
```

## Related content

- [SQL Server backup to URL for Microsoft Azure Blob Storage best practices and troubleshooting](<../sql_server_backup_to_url_best_practices_and_t/_index.md>)
- [Back up and restore: System databases (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-system-databases-sql-server)
- [Tutorial: Use Azure Blob Storage with SQL Server](<../../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/_index.md>)
