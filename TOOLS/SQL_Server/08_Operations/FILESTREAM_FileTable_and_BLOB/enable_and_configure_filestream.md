---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/enable_and_configure_filestream"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/enable-and-configure-filestream"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable and configure FILESTREAM

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/blob/enable-and-configure-filestream)

<!-- explainer:start -->
> **From Microsoft Learn** - To use FILESTREAM, first enable it on the SQL Server Database Engine instance. Learn how to enable FILESTREAM by using SQL Server Configuration Manager.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/enable-and-configure-filestream](https://learn.microsoft.com/en-us/sql/relational-databases/blob/enable-and-configure-filestream); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Before you can start to use FILESTREAM, you must enable FILESTREAM on the instance of the SQL Server Database Engine. This topic describes how to enable FILESTREAM by using SQL Server Configuration Manager.

## <a id="enabling"></a> Enable FILESTREAM

1. On the **Start** menu, navigate to **All Programs > SQL Server > Configuration Tools**, and then select **SQL Server Configuration Manager**.

   > **Note**
   > On newer versions of Windows, follow these instructions to [open SQL Server Configuration Manager](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-configuration-manager).

1. In the list of services, right-click **SQL Server Services**, and then select **Open**.

1. In the **SQL Server Configuration Manager** snap-in, locate the instance of SQL Server on which you want to enable FILESTREAM.

1. Right-click the instance, and then select **Properties**.

1. In the **SQL Server Properties** dialog box, select the **FILESTREAM** tab.

1. Select the **Enable FILESTREAM for Transact-SQL access** check box.

1. If you want to read and write FILESTREAM data from Windows, select **Enable FILESTREAM for file I/O streaming access**. Enter the name of the Windows share in the **Windows Share Name** box.

1. If remote clients must access the FILESTREAM data that is stored on this share, select **Allow remote clients to have streaming access to FILESTREAM data**.

1. Select **Apply**.

1. In SQL Server Management Studio, select **New Query** to display the Query Editor.

1. In Query Editor, enter the following Transact-SQL code:

   ```sql
   EXEC sp_configure filestream_access_level, 2;
   RECONFIGURE;
   ```

1. Select **Execute**.

1. Restart the SQL Server service.

## <a id="best"></a> Best practices

### <a id="config"></a> Physical configuration and maintenance

When you set up FILESTREAM storage volumes, consider the following guidelines:

- Turn off short file names on FILESTREAM computer systems. Short file names take significantly longer to create. To disable short file names, use the Windows **fsutil** utility.

- Regularly defragment FILESTREAM computer systems using magnetic storage.

- Use 64-KB NTFS clusters. Compressed volumes must be set to 4-KB NTFS clusters.

- Disable indexing on FILESTREAM volumes and set `disablelastaccess`. To set `disablelastaccess`, use the Windows **fsutil** utility.

- Disable antivirus scanning of FILESTREAM volumes when it's not necessary. If antivirus scanning is necessary, avoid setting policies that will automatically delete offending files.

- Set up and tune the RAID level for fault tolerance and the performance that is required by an application.

| RAID level | Write performance | Read performance | Fault tolerance | Remarks |
| --- | --- | --- | --- | --- |
| RAID 5 | Normal | Normal | Excellent | Performance is better than one disk or JBOD; and less than RAID 0 or RAID 5 with striping. |
| RAID 0 | Excellent | Excellent | None | |
| RAID 5 + striping | Excellent | Excellent | Excellent | Most expensive option. |

### <a id="database"></a> Physical database design

When you design a FILESTREAM database, consider the following guidelines:

- FILESTREAM columns must be accompanied by a corresponding **uniqueidentifier** ROWGUID column. These kinds of tables must also be accompanied by a unique index. Typically this index isn't a clustered index. If the databases business logic requires a clustered index, you have to make sure that the values stored in the index aren't random. Random values will cause the index to be reordered every time that a row is added or removed from the table.

- For performance reasons, FILESTREAM filegroups and containers should reside on volumes other than the operating system, SQL Server database, SQL Server log, `tempdb`, or paging file.

- Space management and policies aren't directly supported by FILESTREAM. However, you can manage space and apply policies indirectly by assigning each FILESTREAM filegroup to a separate volume and using the volume's management features.
