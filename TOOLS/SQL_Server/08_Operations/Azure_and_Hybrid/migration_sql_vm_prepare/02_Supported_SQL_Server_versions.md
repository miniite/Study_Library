---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migration_sql_vm_prepare/02_Supported_SQL_Server_versions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare environment for a SQL VM migration - SQL Server migration in Azure Arc - Supported SQL Server versions

[← Prerequisites](<01_Prerequisites.md>) · [Permissions →](<03_Permissions.md>) · section 2/8 of [Prepare environment for a SQL VM migration - SQL Server migration in Azure Arc](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Prepare your SQL Server instance enabled by Azure Arc for migration to SQL Server on Azure VMs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server VM migration works with every edition of SQL Server on Windows and Linux.

The following table lists the minimum supported SQL Server versions for migration:

| SQL Server version | Minimum required servicing update |
| --- | --- |
| SQL Server 2025 (17.x) |  [SQL Server 2025 RTM (17.0.1000.7)](https://learn.microsoft.com/en-us/sql/sql-server/sql-server-2025-release-notes) |
| SQL Server 2022 (16.x) |  [SQL Server 2022 RTM (16.0.1000.6)](https://learn.microsoft.com/en-us/sql/sql-server/sql-server-2022-release-notes) | 
| SQL Server 2019 (15.x) | [SQL Server 2019 RTM (15.0.2000.5)](https://learn.microsoft.com/en-us/sql/sql-server/sql-server-2019-release-notes) |
| SQL Server 2017 (14.x) | [SQL Server 2017 RTM (14.0.1000.169)](https://learn.microsoft.com/en-us/sql/sql-server/sql-server-2017-release-notes) | 
| SQL Server 2016 (13.x) | [SQL Server 2016 RTM (13.0.1400.361)](https://learn.microsoft.com/en-us/sql/sql-server/sql-server-2016-release-notes) |
| SQL Server 2014 (12.x)| [SQL Server 2014 RTM (12.0.2000.8)](https://learn.microsoft.com/en-us/sql/sql-server/sql-server-2014-release-notes) |
| SQL Server 2012 (11.x)| [SQL Server 2012 RTM (11.0.2100.60)](https://learn.microsoft.com/en-us/sql/sql-server/sql-server-2012-release-notes) |
