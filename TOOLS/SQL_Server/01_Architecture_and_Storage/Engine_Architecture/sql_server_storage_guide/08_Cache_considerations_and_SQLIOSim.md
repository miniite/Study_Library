---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/sql_server_storage_guide/08_Cache_considerations_and_SQLIOSim"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server I/O fundamentals - Cache considerations and SQLIOSim

[← Storage considerations](<07_Storage_considerations.md>) · [Support for I/O issues →](<09_Support_for_I_O_issues.md>) · section 8/10 of [SQL Server I/O fundamentals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Learn how storage choice and caching affect SQL Server performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To confirm transactional durability guarantees, validate your I/O subsystem by using **SQLIOSim** before moving to production. This utility simulates heavy asynchronous read and write activity to a simulated data device and log device. For more information, see [Use the SQLIOSim utility to simulate SQL Server activity on a disk subsystem](https://learn.microsoft.com/en-us/troubleshoot/sql/tools/sqliosim-utility-simulate-activity-disk-subsystem). For broader storage benchmarking, you can also use the **[diskspd](https://github.com/microsoft/diskspd)** storage testing tool.

> **Note**
> Ensure that any alternate caching mechanism can properly handle multiple types of failure.

Many PC manufacturers order the drives with the write cache disabled. However, testing shows that this condition might not always be the case, so you should always test it completely. If you have any questions about the caching status of your storage device, contact the manufacturer and obtain the appropriate utility to disable write-caching operations. On older storage media, you might also need jumper settings.

SQL Server requires systems to support *guaranteed delivery to stable media*, as outlined under the [SQL Server I/O Reliability Program Requirements](https://download.microsoft.com/download/f/1/e/f1ecc20c-85ee-4d73-baba-f87200e8dbc2/sql_server_io_reliability_program_review_requirements.pdf).

### Improper write caching risks

When you enable write caching without proper safeguards, some storage subsystems acknowledge write operations as complete before data is safely written to durable media. If a power loss or system failure occurs, this condition can result in:

- Data loss, where committed transactions are never persisted.
- Database corruption due to broken write-order guarantees.

> **Important**
> Disable write caching for SQL Server data and log drives unless you confirm through hardware vendor documentation that:
>
> - The cache is battery-backed or uses persistent flash storage.
> - The drive guarantees durability across power outages and system crashes.
>
> External UPS devices aren't sufficient because they might not protect against all failure modes, such as a controller firmware fault.
