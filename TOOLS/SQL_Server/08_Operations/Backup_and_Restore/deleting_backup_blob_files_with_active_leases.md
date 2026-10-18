---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/deleting_backup_blob_files_with_active_leases"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/deleting-backup-blob-files-with-active-leases"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delete backup blob files with active leases

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/deleting-backup-blob-files-with-active-leases)

<!-- explainer:start -->
> **From Microsoft Learn** - If a SQL Server backup or restore fails, a blob in Azure Storage can become orphaned. Learn how to delete an orphaned blob.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/deleting-backup-blob-files-with-active-leases](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/deleting-backup-blob-files-with-active-leases); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

When you back up to or restore from Microsoft Azure storage, SQL Server acquires an infinite lease to lock exclusive access to the blob. When the backup or restore process finishes successfully, the process releases the lease. If a backup or restore fails, the backup process tries to clean up any invalid blobs. However, if prolonged or sustained network connectivity failure causes the backup to fail, the backup process might not be able to access the blob and the blob might remain orphaned. This condition means the blob can't be written to or deleted until the lease is released. This article describes how to release (break) the lease and delete the blob.
  
For more information, see [Lease Blob (REST API)](https://learn.microsoft.com/en-us/rest/api/storageservices/Lease-Blob). 
  
If the backup operation fails, it can result in an invalid backup file. The backup blob file might also have an active lease, preventing it from being deleted or overwritten. To delete or overwrite such blobs, first release (break) the lease. If backup failures occur, clean up leases and delete blobs. You can also periodically clean up leases and delete blobs as part of your storage management tasks.  
  
If a restore failure occurs, subsequent restores aren't blocked, so active lease might not be an issue. You only need to break the lease when you need to overwrite or delete the blob.  
  
## Manage orphaned blobs

The steps in this section describe how to clean up after failed backup or restore activity by using PowerShell.  
  
1. **Identify blobs with leases:** If you have a script or a process that runs the backup processes, you might be able to capture the failure within the script or process and use that failure to clean up the blobs. You can also use the `LeaseStats` and `LeastState` properties to identify blobs with leases on them. After you identify the blobs, review the list and verify the validity of the backup file before deleting the blob.  
  
1. **Break the lease:** An authorized request can break the lease without supplying a lease ID. For more information, see [Lease Blob](https://learn.microsoft.com/en-us/rest/api/storageservices/Lease-Blob).
  
    > **Tip**
    > SQL Server uses a lease ID to establish exclusive access during the restore operation. The restore lease ID is BAC2BAC2BAC2BAC2BAC2BAC2BAC2BAC2.  
  
1. **Delete the Blob:** To delete a blob with an active lease, first break the lease.  

###  <a name="Code_Example"></a> PowerShell script example  
  
> **Important**
> If you're running PowerShell 2.0, you might have problems loading the Microsoft WindowsAzure.Storage.dll assembly. Upgrade [Powershell](https://learn.microsoft.com/en-us/powershell/) to solve the problem. You can also use the following workaround to create or modify the powershell.exe.config file to load .NET 2.0 and .NET 4.0 assemblies at runtime:  
>
> ```xml
> <?xml version="1.0"?>
>     <configuration>
>         <startup useLegacyV2RuntimeActivationPolicy="true">
>             <supportedRuntime version="v4.0.30319"/>
>             <supportedRuntime version="v2.0.50727"/>
>         </startup>
>     </configuration>  
> ```  
  
 The following example script identifies blobs with active leases and then breaks them. The example also demonstrates how filter for release lease IDs.  
  
#### Tips on running this script
  
> **Warning**
> If a backup to Azure Blob Storage is running at the same time as this script, the backup can fail since this script breaks the lease that the backup is trying to concurrently acquire. Run this script during a maintenance window or when no backups are running or expected to run.  
  
- Before you run this script, add values for the storage account, storage key, container, and the Azure storage assembly path and name parameters. The path of the storage assembly is the installation directory of the instance of SQL Server. The file name for the storage assembly is Microsoft.WindowsAzure.Storage.dll.
  
- If there are no blobs with locked leases, you see the following message: `There are no blobs with locked lease status`
  
- If there are blobs with locked leases, you see the following messages: `Breaking Leases`, `The lease on <URL of the Blob> is a restore lease: You will see this message only if you have a blob with a restore lease that is still active.`, and `The lease on <URL of the Blob> is not a restore lease Breaking lease on <URL of the Bob>.`
  
```powershell
$storageAccount = "<myStorageAccount>"
$storageKey = "<myStorageKey>"
$blobContainer = "<myBlobContainer>"
$storageAssemblyPathName = "<myStorageAssemblyPathName>"
  
# well known Restore Lease ID  
$restoreLeaseId = "BAC2BAC2BAC2BAC2BAC2BAC2BAC2BAC2"  
  
# load the storage assembly without locking the file for the duration of the PowerShell session  
$bytes = [System.IO.File]::ReadAllBytes($storageAssemblyPathName)  
[System.Reflection.Assembly]::Load($bytes)  
  
$cred = New-Object 'Microsoft.WindowsAzure.Storage.Auth.StorageCredentials' $storageAccount, $storageKey  
$client = New-Object 'Microsoft.WindowsAzure.Storage.Blob.CloudBlobClient' "https://$storageAccount.blob.core.windows.net", $cred  
$container = $client.GetContainerReference($blobContainer)  
  
# list all the blobs  
$blobs = $container.ListBlobs($null,$true)
  
# filter blobs that are have Lease Status as "locked"
$lockedBlobs = @()  
foreach($blob in $blobs)  
{  
    $blobProperties = $blob.Properties
    if($blobProperties.LeaseStatus -eq "Locked")  
    {  
        $lockedBlobs += $blob  
    }  
}  

if($lockedBlobs.Count -gt 0)  
{  
    Write-Host "Breaking leases..."
    foreach($blob in $lockedBlobs )
    {  
        try  
        {  
            $blob.AcquireLease($null, $restoreLeaseId, $null, $null, $null)  
            Write-Host "The lease on $($blob.Uri) is a restore lease."  
        }  
        catch [Microsoft.WindowsAzure.Storage.StorageException]  
        {  
            if($_.Exception.RequestInformation.HttpStatusCode -eq 409)  
            {  
                Write-Host "The lease on $($blob.Uri) is not a restore lease."  
            }  
        }  
  
        Write-Host "Breaking lease on $($blob.Uri)."  
        $blob.BreakLease($(New-TimeSpan), $null, $null, $null) | Out-Null  
    }  
} else { Write-Host " There are no blobs with locked lease status." }
```  
  
## Related content

- [SQL Server backup to URL for Microsoft Azure Blob Storage best practices and troubleshooting](<sql_server_backup_to_url_best_practices_and_t/_index.md>)
