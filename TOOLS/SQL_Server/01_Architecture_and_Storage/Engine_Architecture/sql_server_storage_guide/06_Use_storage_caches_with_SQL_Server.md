---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/sql_server_storage_guide/06_Use_storage_caches_with_SQL_Server"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server I/O fundamentals - Use storage caches with SQL Server

[← On-disk write caching risks](<05_On_disk_write_caching_risks.md>) · [Storage considerations →](<07_Storage_considerations.md>) · section 6/10 of [SQL Server I/O fundamentals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Learn how storage choice and caching affect SQL Server performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A database system is primarily responsible for the accurate storage and retrieval of data, even during unexpected system failures.

The system must guarantee the atomicity and durability of transactions while accounting for current execution, multiple transactions, and various failure points. This property is often referred to as the ACID (Atomicity, Consistency, Isolation, and Durability) properties.

This section addresses the implications of storage caches. For more information on caching and alternate failure mode discussions, see:

- [86903 SQL Server and caching disk controllers](https://support.microsoft.com/help/86903)
- [Description of logging and data storage algorithms that extend data reliability in SQL Server](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/database-file-operations/logging-data-storage-algorithms)

Also review the following archived content:

- [SQL Server 2000 I/O Basics](https://learn.microsoft.com/en-us/previous-versions/cc966500(v=technet.10))
- [SQL Server I/O Basics Chapter 2](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server-2005/administrator/cc917726(v=technet.10))

The concepts in these two articles remain broadly applicable to current versions of SQL Server.

### Battery-backed caching solutions

Enhanced caching controller systems disable on-disk cache and provide a functional battery-backed caching solution. These caches can maintain the data in the cache for several days and even allow the caching card to be placed in a second computer. When power is properly restored, the unwritten data is completely flushed before any further data access is allowed. Many of these systems allow you to establish a percentage of read versus write cache for optimal performance. Some systems contain large memory storage areas. Some hardware vendors provide high-end battery-backed drive caching systems with multiple gigabytes of cache. These systems can significantly improve database performance. Battery-backed caching solutions provide the durability and consistency of data that SQL Server expects.

### Storage subsystem implementations

Storage subsystems exist in many types. Two common examples are RAID (redundant array of independent disks) and SAN (storage area network). These systems typically use SCSI-based drives. The following section describes high-level storage considerations.

#### SCSI, SAS, and NVMe

SCSI, SAS, and NVMe storage devices:

- Are typically designed for heavy-duty use.
- Are typically targeted at multiuser, server-based implementations.
- Typically have better mean time to failure rates than other implementations.
- Contain sophisticated heuristics to help predict imminent failures.

<a id="iscsi"></a>

> **Note**
> SQL Server supports Internet Small Computer System Interface (iSCSI) technology components that meet the requirements of the [Windows Hardware Compatibility Program](https://learn.microsoft.com/en-us/windows-hardware/design/compatibility/whcp-certification-process). Although SQL Server doesn't interact directly with iSCSI, it operates seamlessly because Windows presents iSCSI storage as standard drives. SQL Server can then read from, and write to, remote block-level storage across IP networks. Since iSCSI depends on networks, you can experience delays or bottlenecks. Ensure the server's caching performance is optimal, and latency is minimized. For more information, see [iSCSI Target Server Scalability Limits](https://learn.microsoft.com/en-us/windows-server/storage/iscsi/iscsi-target-server-limits).

#### Non-SCSI

Other drive implementations, such as IDE, ATA, and SATA:

- Are typically designed for light to medium-duty use.
- Are typically targeted at single-user applications.

Non-SCSI, desktop-based controllers require more main processor (CPU) bandwidth and are frequently limited by a single active command. For example, when a non-SCSI drive is adjusting a bad block, the drive requires that the host commands wait. The ATA bus presents another example: the ATA bus supports two devices, but only a single command can be active. This limitation leaves one drive idle while the other drive services the pending command. RAID systems built on desktop technologies can all experience these symptoms and be greatly affected by the slowest responder. Unless these systems use advanced designs, their performance isn't as efficient as the performance of SCSI-based systems.
