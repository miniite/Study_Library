---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/filestream_sql_server/03_Recommendations_and_guidelines_for"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILESTREAM (SQL Server) - Recommendations and guidelines for improving FILESTREAM performance

[← Access BLOB Data with Transact-SQL and File System Streaming Access](<02_Access_BLOB_Data_with_Transact_SQL.md>) · [Related tasks →](<04_Related_tasks.md>) · section 3/4 of [FILESTREAM (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn about FILESTREAM, a SQL Server feature that stores data in the file system. Read about how it stores, secures, and provides access to data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The SQL Server FILESTREAM feature allows you to store varbinary(max) binary large object data as files in the file system. When you have a large number of rows in FILESTREAM containers, which are the underlying storage for both FILESTREAM columns and FileTables, you can end up with a file system volume that contains large number of files. To achieve best performance when processing the integrated data from the database and the file system, it's important to ensure the file system is tuned optimally. The following are some of the tuning options that are available from a file system perspective:

- Altitude check for the SQL Server FILESTREAM filter driver (for example, `rsfx0100.sys`). Evaluate all the filter drivers loaded for the storage stack associated with a volume where the FILESTREAM feature stores files and make sure that rsfx driver is located at the bottom of the stack. You can use the FLTMC.EXE control program to enumerate the filter drivers for a specific volume. Here's a sample output from the FLTMC utility: `C:\Windows\System32>fltMC.exe` filters

  | Filter Name | Num Instances | Altitude | Frame |
  | --- | --- | --- | --- |
  | Sftredir | 1 | 406000 | 0 |
  | MpFilter | 9 | 328000 | 0 |
  | luafv | 1 | 135000 | 0 |
  | FileInfo | 9 | 45000 | 0 |
  | RsFx0103 | 1 | 41001.03 | 0 |

- Check that the server has the "last access time" property disabled for the files. This file system attribute is maintained in the registry:
  Key Name: `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem`
  Name: NtfsDisableLastAccessUpdate
  Type: REG_DWORD
  Value: 1

- Check that the server has 8.3 naming disabled. This file system attribute is maintained in the registry:
  Key Name: `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem`
  Name: NtfsDisable8dot3NameCreation
  Type: REG_DWORD
  Value: 1

- Check that the FILESTREAM directory containers don't have file system encryption or file system compression enabled, as these can introduce a level of overhead when accessing these files.

- From an elevated command prompt, run fltmc instances and make sure that no filter drivers are attached to the volume where you try to restore.

- Check that FILESTREAM directory containers don't have more than 300,000 files. You can use the information from `sys.database_files` catalog view to find out which directories in the file system store `FILESTREAM-related` files. This can be prevented by having multiple containers. (See the next bullet item for more information.)

- With only one FILESTREAM filegroup, all data files are created under the same folder. File creation of very large numbers of files might be affected by large NTFS indices, which can also become fragmented.

  - Having multiple filegroups generally should help with this (the application uses partitioning or has multiple tables, each going to its own filegroup).

  - With SQL Server 2012 (11.x) and later versions, you can have multiple containers or files under a FILESTREAM filegroup, and a round-robin allocation scheme will apply. Therefore the number of NTFS files per directory gets smaller.

- Backup and restore can become faster with multiple FILESTREAM containers, if multiple volumes storing containers are used.

  SQL Server 2012 (11.x) supports multiple containers per filegroup and can make things easier. No complicated partitioning schemes might be needed to manage larger number of files.

- When there are a very large number of FILESTREAM containers in a SQL instance, starting the databases with many FILESTREAM containers might take a long time to register them in the FILESTREAM filter driver. Spreading them in multiple different volumes helps with improving database startup time.

- The NTFS MFT might become fragmented, and that can cause performance issues. The MFT reserved size does depend on volume size, so you might or might not encounter this.

  - You can check the MFT fragmentation with `defrag /A /V C:` (change C: to the actual volume name).

  - You can reserve more MFT space by using fsutil behavior set mftzone 2.

  - FILESTREAM data files should be excluded from antivirus software scanning.

    > **Note**
    > Windows Server 2016 automatically enables Windows Defender. Make sure that Windows Defender is configured to exclude Filestream files. Failure to do this can result in decreased performance for backup and restore operations.

    For more information, see [Configure and validate exclusions for Windows Defender Antivirus scans](https://learn.microsoft.com/en-us/windows/security/threat-protection/microsoft-defender-antivirus/configure-exclusions-microsoft-defender-antivirus).
