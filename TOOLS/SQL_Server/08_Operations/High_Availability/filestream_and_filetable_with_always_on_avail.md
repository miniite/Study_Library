---
id: "TOOLS/SQL_Server/08_Operations/High_Availability/filestream_and_filetable_with_always_on_avail"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/High_Availability"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/filestream-and-filetable-with-always-on-availability-groups-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use FILESTREAM and FileTable with Always On availability groups

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/filestream-and-filetable-with-always-on-availability-groups-sql-server)

<!-- explainer:start -->
> **From Microsoft Learn** - Steps to use either FILESTREAM or FileTable with databases participating in an Always On availability group.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/filestream-and-filetable-with-always-on-availability-groups-sql-server](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/filestream-and-filetable-with-always-on-availability-groups-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) on Windows

This article contains information about the using the FILESTREAM and FileTable features with Always On availability groups in SQL Server.

All FILESTREAM functionality is supported. After a failover, FILESTREAM data is accessible on both readable secondary replicas and on the new primary.

FileTable functionality is partially supported. After a failover, FileTable data is accessible on the primary replica, but FileTable data isn't accessible on readable secondary replicas.

## Prerequisites

- Before adding a database that uses FILESTREAM, with or without FileTable, to an availability group, ensure that FILESTREAM is enabled on every server instance that hosts an availability replica for the availability group. For more information, see [Enable and Configure FILESTREAM](<../FILESTREAM_FileTable_and_BLOB/enable_and_configure_filestream.md>).
- On a Windows Server 2012-based failover cluster, you should apply the hotfix discussed in [Can't access VNN FILESTREAM share when you use the FILESTREAM and FileTable features on a Windows Server 2012-based failover cluster](https://support.microsoft.com/topic/can-t-access-vnn-filestream-share-when-you-use-the-filestream-and-filetable-features-on-a-windows-server-2012-based-failover-cluster-55e0d990-33ec-5097-5e95-4afa145a1bfa) to access file share using Virtual Network Name (VNN). This hotfix is also available at [Microsoft Update Catalog](https://catalog.update.microsoft.com/search.aspx?q=2835620).

## <a id="vnn"></a> Use Virtual Network Names (VNNs) for FILESTREAM and FileTable access

When you enable FILESTREAM on an instance of SQL Server, an instance-level share is created to provide access to the FILESTREAM data. You access this share by using the computer name in the following format:

- `\\<computer_name>\<filestream_share_name>`

In an Always On availability group, however, the name of the computer is virtualized by using a Virtual Network Name, or VNN. When the computer is the primary replica in an availability group, and databases in the availability group contain FILESTREAM data, then a VNN-scoped share is also created to provide access to the FILESTREAM data. This doesn't affect Transact-SQL access to FILESTREAM data. However applications that use file system APIs have to use the VNN-scoped share, which has a path in the following format:

- `\\<VNN>\<filestream_share_name>`

This VNN-scoped share is created when one of the following events occurs.

- You add a database that contains FILESTREAM data to an Always On availability group on the primary replica. In this case, the share `\\<computer_name>\<filestream_share_name>` already exists. The share `\\<VNN>\<filestream_share_name>` is created.

- You enable FILESTREAM for file i/o streaming access on a primary replica that has availability groups. The following shares are created:

  1. `\\<computer_name>\<filestream_share_name>`.
  1. `\\<VNN1>\<filestream_share_name>` for availability group 1.
  1. `\\<VNN2>\<filestream_share_name>` for availability group 2.

These VNN-scoped shares are also propagated to all secondary replicas.

When the database that contains FILESTREAM or FileTable data belongs to an Always On availability group:

- The FILESTREAM and FileTable functions accept or return virtual network names (VNNs) instead of computer names. For more information about these functions, see [FILESTREAM and FileTable Functions (Transact-SQL)](<../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/filestream_and_filetable_functions_transact_s.md>).

- All access to FILESTREAM or FileTable data through the file system APIs should use VNNs instead of computer names.

If your application tries to access the share by using the computer name in the format `\\<computer_name>\<filestream_share_name>` when the database is part of an availability group, then an error is raised.

If your application tries to access the share by using a VNN-scoped path when the database isn't part of an availability group, then the request may succeed. In this case, the virtual network name is resolved to the computer name. However this usage is strongly discouraged, since the VNN-scoped path stops working if the availability group is dropped.

## Related content

- [Enable and configure FILESTREAM](<../FILESTREAM_FileTable_and_BLOB/enable_and_configure_filestream.md>)
- [Enable the prerequisites for FileTable](<../FILESTREAM_FileTable_and_BLOB/enable_the_prerequisites_for_filetable/_index.md>)
- [What is an Always On availability group?](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/overview-of-always-on-availability-groups-sql-server)
