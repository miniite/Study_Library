---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/sql_server_storage_guide/07_Storage_considerations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server I/O fundamentals - Storage considerations

[← Use storage caches with SQL Server](<06_Use_storage_caches_with_SQL_Server.md>) · [Cache considerations and SQLIOSim →](<08_Cache_considerations_and_SQLIOSim.md>) · section 7/10 of [SQL Server I/O fundamentals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Learn how storage choice and caching affect SQL Server performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A desktop-based drive or array can be a low-cost solution for some situations. For example, if you set up a read-only database for reporting, you don't encounter many of the performance factors of an OLTP database when drive caching is disabled.

Storage device sizes continue to increase. Low-cost, high-capacity drives can be appealing. But when you configure the drive for SQL Server and your business response time needs, carefully consider the following issues:

- Access path design
- The requirement to disable the on-disk cache

### Mechanical hard drives

Mechanical drives use spinning magnetic platters for storing data. They're available in several capacities and form factors, such as IDE, SATA, SCSI, and Serial Attached SCSI (SAS). Some SATA drives include failure prediction constructs. SCSI drives are designed for heavier duty cycles and decreased failure rates.

IDE and ATA-based systems can postpone host commands when they perform activities such as bad block adjustment, leading to periods of stalled I/O activity.

SAS benefits include advanced queuing up to 256 levels, and head-of-queue and out-of-order queuing. The SAS backplane is designed in a way that enables the use of both SAS and SATA drives within the same system.

Your SQL Server installation depends on the controller's ability to disable the on-disk cache and to provide a stable I/O cache. Writing data out of order to various drives isn't a hindrance to SQL Server as long as the controller provides the correct stable media caching capabilities. The complexity of the controller design increases with advanced data security techniques such as mirroring.

### Solid-state storage

Solid-state storage has advantages over mechanical (spinning) hard drives, but it's susceptible to many of the same failure patterns as spinning media. You can connect solid-state storage to your server using various interfaces, including NVM Express (NVMe), PCI Express (PCIe), and SATA. Treat the solid-state media as you would spinning media, and make sure that the appropriate safeguards are in place for power failure, such as a battery-backed caching controller.

Common problems caused by a power fault include:

- **Bit corruption**: Records show random bit errors.
- **Flying writes**: Well-formed records end up in the wrong place.
- **Shorn writes**: Operations are partially done at a level below the expected sector size.
- **Metadata corruption**: Metadata in the flash translation layer (FTL) is corrupted.
- **Unresponsive device**: Device doesn't work at all, or mostly doesn't work.
- **Unserializability**: Final state of storage doesn't result from a serializable operation order.

#### 512e

Most solid-state storage devices report 512-byte sector sizes but use 4-KB pages inside the 1-MB erasure blocks. Using 512-byte aligned sectors for the SQL Server log device can generate more read/modify/write (RMW) activities, which can contribute to slower performance and drive wear.

**Recommendation**: Make sure the caching controller is aware of the correct page size of the storage device, and can align physical writes with the solid-state storage infrastructure properly.

#### 0xFFFFFFFF

A newly formatted drive usually holds all zeros. An erased block of a solid-state device is all `1`s, making a raw read of an erased block all `0xFF` characters. However, it's unusual for a user to read an erased block during normal I/O operations.

#### Pattern stamping

A technique used in the past is to write a known pattern to the entire drive. Then as database activity executes against that same drive, incorrect behavior (stale read, lost write, or read of incorrect offset) can be detected when the pattern unexpectedly appears.

This technique doesn't work well on solid-state storage. The erasure and RMW activities for writes destroy the pattern. The solid-state storage garbage collection (GC) activity, wear leveling, proportional/set-aside list blocks, and other optimizations tend to cause writes to acquire different physical locations, unlike spinning media's sector reuse.

#### Firmware

The firmware used in solid-state storage tends to be complex when compared to spinning media counterparts. Many drives use multiple processing cores to handle incoming requests and garbage collection activities. Make sure you keep your solid-state device firmware up to date to avoid known problems.

#### Read data damage and wear leveling

A common garbage collection (GC) approach for solid-state storage helps prevent repeated, read data damage. When reading the same cell repeatedly, it's possible the electron activity can leak and cause damage to neighboring cells. Solid-state storage protects the data with various levels of error correction code (ECC) and other mechanisms.

One such mechanism relates to wear leveling. Solid-state storage keeps track of the read and write activity on the storage device. The garbage collection can determine hot spots or locations wearing faster than other locations. For example, the GC determines that a block is in a read-only state and needs to move. This movement is generally to a block with more wear, so the original block can be used for writes. This process helps balance the wear on the drive, but it moves read-only data to a location that has more wear and mathematically increases the failure chances, even if slightly.

Another side effect of wear leveling can occur with SQL Server. Suppose you execute [DBCC CHECKDB](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-checkdb-transact-sql), and it reports an error. If you run it a second time, there's a small chance that `DBCC CHECKDB` reports additional or a different pattern of errors, because the solid-state storage GC activity might make changes between the `DBCC CHECKDB` executions.

#### OS error 665 and defragmentation

Spinning media needs to keep blocks near one another to reduce the drive's head movement and increase performance. Solid-state storage doesn't have a physical head, which eliminates *seek time*. Many solid-state devices are designed to allow parallel operations on different blocks. Defragmentation of solid-state media is therefore unnecessary. Serial activities are the best I/O patterns to maximize I/O throughput on solid-state storage devices.

> **Note**
> Solid-state storage benefits from the *trim* feature, an operating system (OS) level command that erases blocks that are considered no longer in use. In Windows, use the **Optimize Drives** tool to set a weekly schedule for optimizing drives.

**Recommendations:**

- Use an appropriate, battery-backed controller designed to optimize write activities. This choice can improve performance, reduce drive wear, and lower physical fragmentation levels.

- Consider using the [ReFS](https://learn.microsoft.com/en-us/windows-server/storage/refs/refs-overview) file system to avoid the NTFS attribute limitations.

- Make sure the file growth settings are appropriate.

For more information on troubleshooting OS error 665 as it relates to fragmentation, see [OS errors 665 and 1450 are reported for SQL Server files](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/database-file-operations/1450-and-665-errors-running-dbcc-checkdb).

#### Compression

As long as the drive maintains the intent of stable media, compression can extend the drive life and might positively affect performance. However, some firmware might already compress data invisibly. Remember to test new storage scenarios before deploying them to your production environment.

#### Summary

- Maintain proper backup and disaster recovery procedures and processes.
- Keep your firmware up to date.
- Listen closely to your hardware manufacturer's guidance.

## Drive cache configuration

To use a drive with SQL Server, disable drive caching. By default, the drive cache is enabled. In Windows Server, use the **Disk Properties** > **Hardware** > **Policy** tab to disable write caching at the OS level.

Don't rely on OS-level settings alone. Some drives ignore Windows settings and require manufacturer-provided utilities or firmware settings to disable write caching. Confirm through vendor tools that write caching is actually disabled.

> **Note**
> Even with write caching disabled, drive firmware might introduce internal optimizations that delay flush commands. Always confirm the effective cache state before deployment by using testing tools such as **SQLIOSim**.
