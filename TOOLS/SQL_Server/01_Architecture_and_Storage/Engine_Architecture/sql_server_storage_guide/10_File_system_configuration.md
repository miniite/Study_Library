---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/sql_server_storage_guide/10_File_system_configuration"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server I/O fundamentals - File system configuration

[← Support for I/O issues](<09_Support_for_I_O_issues.md>) · [overview ↑](<_index.md>) · section 10/10 of [SQL Server I/O fundamentals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Learn how storage choice and caching affect SQL Server performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table provides links to additional information for specific I/O configurations.

| Configuration | Details |
| --- | --- |
| File system features | SQL Server databases aren't supported on compressed volumes, except for read-only files. For more information, see:<br /><br />- [Description of support for SQL Server databases on compressed volumes](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/database-file-operations/support-databases-compressed-volumes)<br />- [Decreased performance in SQL Server when you use EFS to encrypt database files](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/decreased-performance-use-efs) |
| **Physical layout and design** | - [Physical Database Storage Design](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server-2005/administrator/cc966414(v=technet.10))<br />- [Scalable Shared Databases Overview](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server-2008-r2/ms345392(v=sql.105)) |
| `tempdb` | - [Microsoft SQL Server I/O subsystem requirements for the tempdb database](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/database-file-operations/io-subsystem-requirements-tempdb)<br />- [Recommendations to reduce allocation contention in SQL Server tempdb database](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/recommendations-reduce-allocation-contention) |
| **Diagnostics** | - [Asynchronous disk I/O appears as synchronous on Windows](https://learn.microsoft.com/en-us/previous-versions/troubleshoot/windows/win32/asynchronous-disk-io-synchronous)<br />- [SQL Server diagnostics detects unreported I/O problems due to stale reads or lost writes](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/database-file-operations/diagnostics-for-unreported-io-problems)<br />- [MSSQLSERVER error 823](https://learn.microsoft.com/en-us/sql/relational-databases/errors-events/mssqlserver-823-database-engine-error) |
| **Network attached storage (NAS)** | - [Description of support for network database files in SQL Server](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/database-file-operations/support-network-database-files) |
| **Always On AG and FCI** | - [Prerequisites, restrictions, and recommendations for Always On availability groups](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/prereqs-restrictions-recommendations-always-on-availability)<br />- [Always On failover cluster instances](https://learn.microsoft.com/en-us/sql/sql-server/failover-clusters/windows/always-on-failover-cluster-instances-sql-server) |

## Related content

- [Page and extent architecture guide](<../../Pages_and_Extents/pages_and_extents_architecture_guide/_index.md>)
- [Memory management architecture guide](<../memory_management_architecture_guide/_index.md>)
- [Storage: Performance best practices for SQL Server on Azure VMs](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/performance-guidelines-best-practices-storage)
- [SQL Server On Linux: Forced Unit Access (FUA) Internals](https://techcommunity.microsoft.com/blog/sqlserver/sql-server-on-linux-forced-unit-access-fua-internals/3199102)
- [SQL Server I/O Basics, Chapter 2](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server-2005/administrator/cc917726(v=technet.10))
