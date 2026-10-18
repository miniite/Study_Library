---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/sql_server_storage_guide/01_Disk_I_O"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server I/O fundamentals - Disk I/O

[← overview](<_index.md>) · [Write caching in storage controllers →](<02_Write_caching_in_storage_controlle.md>) · section 1/10 of [SQL Server I/O fundamentals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Learn how storage choice and caching affect SQL Server performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The buffer manager only performs reads and writes to the database. Other file and database operations, such as open, close, extend, and shrink, are handled by the database manager and file manager components.

Disk I/O operations by the buffer manager have the following characteristics:

- I/O is typically performed asynchronously, which allows the calling thread to continue processing while the I/O operation takes place in the background. Under some circumstances, such as misaligned log I/O, synchronous I/Os can occur.

- All I/Os are issued in the calling threads unless the affinity I/O option is in use. The [affinity I/O mask](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/affinity-input-output-mask-server-configuration-option) option binds SQL Server disk I/O to a specified subset of CPUs. In high-end SQL Server online transactional processing (OLTP) environments, this extension can enhance the performance of SQL Server threads issuing I/Os.

- Multiple page I/Os are accomplished with scatter-gather I/O, which allows data to be transferred into or out of noncontiguous areas of memory. SQL Server can quickly fill or flush the buffer cache while avoiding multiple physical I/O requests.

### Long I/O requests

The buffer manager reports any I/O request that is outstanding for at least 15 seconds. This process helps the system administrator distinguish between SQL Server problems and I/O subsystem problems. Error message [MSSQLSERVER_833](https://learn.microsoft.com/en-us/sql/relational-databases/errors-events/mssqlserver-833-database-engine-error) is reported and appears in the SQL Server error log as follows:

```output
SQL Server has encountered ## occurrence(s) of I/O requests taking longer than 15 seconds to complete on file [##] in database [##] (#). The OS file handle is 0x00000. The offset of the latest long I/O is: 0x00000.
```

A long I/O can be either a read or a write operation. The message doesn't currently indicate which. Long-I/O messages are warnings, not errors. They don't indicate problems with SQL Server but with the underlying I/O system. The messages help the system administrator find the cause of poor SQL Server response times more quickly, and distinguish problems that are outside the control of SQL Server. As such, they don't require any action, but the system administrator should investigate why the I/O request took so long, and whether the time is justifiable.

### Causes of long I/O requests

A long I/O message can indicate that an I/O is permanently blocked and will never complete (known as lost I/O), or merely that it isn't complete yet. You can't tell from the message which scenario is the case, although a lost I/O often leads to a latch timeout.

Long I/Os often indicate a SQL Server workload that's too intense for the disk subsystem. An inadequate disk subsystem might be indicated when:

- Multiple long I/O messages appear in the error log during a heavy SQL Server workload.
- Performance Monitor counters show long disk latencies, long disk queues, or no disk idle time.

A component in the I/O path (for example, a driver, controller, or firmware) can cause long I/Os by continually postponing servicing an old I/O request, in favor of servicing newer requests. This problem can occur in interconnected environments, such as [iSCSI](#iscsi) and Fibre Channel networks (either due to a misconfiguration or path failure). The Performance Monitor tool can make this problem difficult to confirm because most I/Os are being serviced promptly. Workloads that perform large amounts of sequential I/O, such as backup and restore, table scans, sorting, creating indexes, bulk loads, and zeroing out files, can aggravate long I/O requests.

Isolated long I/Os that don't appear related to any of the previous conditions can be caused by a hardware or driver problem. The system event log might contain a related event that helps to diagnose the problem.

### I/O performance issues caused by inefficient queries or filter drivers

Slow I/O can be caused by queries that aren't written efficiently or tuned properly with indexes and statistics. Another common factor in I/O latency is the presence of antivirus or other security programs that scan database files. This scanning software might extend to the network layer, which adds network latency, in turn indirectly affecting database latency. Although the scenario described about [15-second I/O](#long-io-requests) is more common with hardware components, shorter I/O delays are more frequently observed with unoptimized queries or misconfigured antivirus programs.

For detailed information on how to address these issues, see [Troubleshoot slow SQL Server performance caused by I/O issues](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/troubleshoot-sql-io-performance).

For information on how to configure antivirus protection on SQL Server, see [Configure antivirus software to work with SQL Server](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/security/antivirus-and-sql-server).
