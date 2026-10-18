---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/02_1_Create_stored_access_policy_and"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Use Azure Blob Storage with SQL Server - 1 - Create stored access policy and shared access storage

[← Prerequisites](<01_Prerequisites.md>) · [2 - Create a SQL Server credential using a shared access signature →](<03_2_Create_a_SQL_Server_credential_u.md>) · section 2/11 of [Tutorial: Use Azure Blob Storage with SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - Tutorial: Use Azure Blob Storage with SQL Server
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this section, you use an [Azure PowerShell](https://learn.microsoft.com/en-us/powershell/azure/) script to create a shared access signature on an Azure Blob Storage container using a stored access policy.

> **Note**
> This script is written using Azure PowerShell 5.0.10586.

A shared access signature is a URI that grants restricted access rights to containers, blobs, queues, or tables. A stored access policy provides an extra level of control over shared access signatures on the server side including revoking, expiring, or extending access. When using this new enhancement, you need to create a policy on a container with at least read, write, and list rights.

You can create a stored access policy and a shared access signature by using Azure PowerShell, the Azure Storage SDK, the Azure REST API, or a third-party utility. This tutorial demonstrates how to use an Azure PowerShell script to complete this task. The script uses the Resource Manager deployment model and creates the following new resources

- Resource group
- Storage account
- Azure Blob Storage container
- SAS policy

This script starts by declaring several variables to specify the names for the previous resources and the names of the following required input values:

- A prefix name used in naming other resource objects
- Subscription name
- Data center location

The script completes by generating the appropriate `CREATE CREDENTIAL` statement that you use in [2 - Create a SQL Server credential using a shared access signature](#2---create-a-sql-server-credential-using-a-shared-access-signature). This statement is copied to your clipboard for you and is output to the console for you to see.

To create a policy on the container and generate a Shared Access Signature (SAS), follow these steps:

1. Open Window PowerShell or Windows PowerShell ISE (see previous version requirements).

1. Edit and then execute the following script:

   ```powershell
   # Define global variables for the script
   $prefixName = '<a prefix name>'               # used as the prefix for the name for various objects
   $subscriptionID = '<your subscription ID>'    # the ID  of subscription name you will use
   $locationName = '<a data center location>'    # the data center region you will use
   $storageAccountName = $prefixName + 'storage' # the storage account name you will create or use
   $containerName = $prefixName + 'container'    # the storage container name to which you will attach the SAS policy with its SAS token
   $policyName = $prefixName + 'policy'          # the name of the SAS policy

   # Set a variable for the name of the resource group you will create or use
   $resourceGroupName = $prefixName + 'rg'

   # Add an authenticated Azure account for use in the session
   Connect-AzAccount

   # Set the tenant, subscription and environment for use in the rest of
   Set-AzContext -SubscriptionId $subscriptionID

   # Create a new resource group - comment out this line to use an existing resource group
   New-AzResourceGroup -Name $resourceGroupName -Location $locationName

   # Create a new Azure Resource Manager storage account - comment out this line to use an existing Azure Resource Manager storage account
   New-AzStorageAccount -Name $storageAccountName -ResourceGroupName $resourceGroupName -Type Standard_RAGRS -Location $locationName

   # Get the access keys for the Azure Resource Manager storage account
   $accountKeys = Get-AzStorageAccountKey -ResourceGroupName $resourceGroupName -Name $storageAccountName

   # Create a new storage account context using an Azure Resource Manager storage account
   $storageContext = New-AzStorageContext -StorageAccountName $storageAccountName -StorageAccountKey $accountKeys[0].Value

   # Creates a new container in Blob Storage
   $container = New-AzStorageContainer -Context $storageContext -Name $containerName

   # Sets up a Stored Access Policy and a Shared Access Signature for the new container
   $policy = New-AzStorageContainerStoredAccessPolicy -Container $containerName -Policy $policyName -Context $storageContext -StartTime $(Get-Date).ToUniversalTime().AddMinutes(-5) -ExpiryTime $(Get-Date).ToUniversalTime().AddYears(10) -Permission rwld

   # Gets the Shared Access Signature for the policy
   $sas = New-AzStorageContainerSASToken -name $containerName -Policy $policyName -Context $storageContext
   Write-Host 'Shared Access Signature= '$($sas.Substring(1))''

   # Sets the variables for the new container you just created
   $container = Get-AzStorageContainer -Context $storageContext -Name $containerName
   $cbc = $container.CloudBlobContainer

   # Outputs the Transact-SQL to the clipboard and to the screen to create the credential using the Shared Access Signature
   Write-Host 'Credential T-SQL'
   $tSql = "CREATE CREDENTIAL [{0}] WITH IDENTITY='SHARED ACCESS SIGNATURE', SECRET='{1}'" -f $cbc.Uri, $sas
   Set-Clipboard -Value $tSql
   Write-Host $tSql

   # Once you're done with the tutorial, remove the resource group to clean up the resources.
   # Remove-AzResourceGroup -Name $resourceGroupName
   ```

1. After the script completes, the `CREATE CREDENTIAL` statement is in your clipboard for use in the next section.
