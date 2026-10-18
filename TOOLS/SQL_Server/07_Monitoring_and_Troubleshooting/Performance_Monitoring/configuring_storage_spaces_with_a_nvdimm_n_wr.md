---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring/configuring_storage_spaces_with_a_nvdimm_n_wr"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/configuring-storage-spaces-with-a-nvdimm-n-write-back-cache"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configuring Storage Spaces with a NVDIMM-N write-back cache

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/configuring-storage-spaces-with-a-nvdimm-n-write-back-cache)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up a mirrored storage space with a mirrored NVDIMM-N write-back cache as a virtual drive to store the SQL Server transaction log.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/configuring-storage-spaces-with-a-nvdimm-n-write-back-cache](https://learn.microsoft.com/en-us/sql/relational-databases/performance/configuring-storage-spaces-with-a-nvdimm-n-write-back-cache); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  Windows Server 2016 introduced support for NVDIMM-N devices that allow for extremely fast input/output (I/O) operations. One attractive way of using such devices is as a write-back cache to achieve low write latencies. This article discusses how to set up a mirrored storage space with a mirrored NVDIMM-N write-back cache as a virtual drive to store the SQL Server transaction log. If you are looking to utilize it to also store data tables or other data, you may include more disks in the storage pool, or create multiple pools, if isolation is important.  
    
## Identify the right disks  
 Setup of storage spaces in Windows Server 2016, especially with advanced features, such as write-back caches is most easily achieved through PowerShell. The first step is to identify which disks should be part of the Storage Spaces pool that the virtual disk will be created from. NVDIMM-Ns have a media type and bus-type of SCM (storage class memory), which can be queried via the `Get-PhysicalDisk` PowerShell cmdlet.  
  
```powershell  
Get-PhysicalDisk | Select FriendlyName, MediaType, BusType  
```  
  
 ![Screenshot of a Windows Powershell window showing the output of the Get-PhysicalDisk cmdlet.](<../../_media/get_physicaldisk_f10b44.png>)  
  
> **Note**
>  With NVDIMM-N devices, you no longer need to specifically select the devices that can be write-back cache targets.  
  
 In order to build a mirrored virtual disk with mirrored write-back cache, at least two NVDIMM-Ns, and two other disks are needed. Assigning the desired physical disks to a variable before building the pool makes the process easier.  
  
```powershell  
$pd =  Get-PhysicalDisk | Select FriendlyName, MediaType, BusType | WHere-Object {$_.FriendlyName -like 'MK0*' -or $_.FriendlyName -like '2c80*'}  
```  
  
 The screenshot shows the $pd variable and the two SSDs and two NVDIMM-Ns it is assigned to returned using the following PowerShell cmdlet:
  
```powershell  
$pd | Select FriendlyName, MediaType, BusType  
```  
  
 ![Screenshot of a Windows Powershell window showing the output of the $pd cmdlet.](<../../_media/select_friendlyname_9335f8.png>)  
  
## Create the Storage Pool  
 Using the $pd variable containing the PhysicalDisks, it is easy to build the storage pool using the `New-StoragePool` PowerShell cmdlet.  
  
```powershell  
New-StoragePool -StorageSubSystemFriendlyName "Windows Storage*" -FriendlyName NVDIMM_Pool -PhysicalDisks $pd  
```  
  
 ![Screenshot of a Windows Powershell window showing the output of the New-StoragePool cmdlet.](<../../_media/new_storagepool_a4e80e.png>)  
  
## Create the Virtual Disk and Volume  
 Now that a pool has been created, the next step is to carve out a virtual disk and format it. In this case only one virtual disk will be created and the `New-Volume` PowerShell cmdlet can be used to streamline this process:  
  
```powershell  
New-Volume -StoragePool (Get-StoragePool -FriendlyName NVDIMM_Pool) -FriendlyName Log_Space -Size 300GB -FileSystem NTFS -AccessPath S: -ResiliencySettingName Mirror  
```  
  
 ![Screenshot of a Windows Powershell window showing the output of the New-Volume cmdlet.](<../../_media/new_volume_5b6a70.png>)  
  
 The virtual disk has been created, initialized, and formatted with NTFS. The screen capture below shows that it has a size of 300 GB and a write-cache size of 1 GB, which will be hosted on the NVDIMM-Ns.  
  
 ![Screenshot of a Windows Powershell window showing the output of the Get-VirtualDisk cmdlet.](<../../_media/get_virtualdisk_00332c.png>)  
  
 You can now view this new volume visible in your server. You can now use this drive for your SQL Server transaction log.  
  
 ![Screenshot of a File Explorer window on the This PC page showing the Log_Space drive.](<../../_media/log_space_drive_638797.png>)  
  
## Related content

- [Windows Storage Spaces in Windows 10 and Windows 11](https://windows.microsoft.com/windows-10/storage-spaces-windows-10)
- [Windows Storage Spaces in Windows 2012 R2](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/hh831739(v=ws.11))
- [The transaction log](https://learn.microsoft.com/en-us/sql/relational-databases/logs/the-transaction-log-sql-server)
- [View or change the default locations for data and log files](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/view-or-change-the-default-locations-for-data-and-log-files)
