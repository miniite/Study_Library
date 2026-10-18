---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migration_sql_mi_prepare_log_replay_service/01_Prerequisites_Supported_SQL_Server"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare environment for LRS migration - SQL Server migration in Azure Arc - Prerequisites + Supported SQL Server versions

[← overview](<_index.md>) · [Permissions →](<02_Permissions.md>) · section 1/6 of [Prepare environment for LRS migration - SQL Server migration in Azure Arc](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Prepare your SQL Server instance enabled by Azure Arc for migration to Azure SQL Managed Instance by using the Log Replay Service.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

To migrate your SQL Server databases to Azure SQL Managed Instance through the Azure portal, you need the following prerequisites:

- An active Azure subscription. If you don't have one, [create a free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- A [supported](#supported-sql-server-versions) instance of SQL Server [enabled by Azure Arc](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/overview) with the [latest version](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/release-notes) of the Azure extension for SQL Server. To upgrade your extension, see [Upgrade the extension](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/connect#upgrade-the-extension).

Migration with LRS works with every edition of SQL Server on Windows. While migration to both the General Purpose and Business Critical service tiers of SQL Managed Instance is supported, migrating directly to the Business Critical service tier has some [important limitations](#limitations-when-migrating-to-the-business-critical-service-tier) to consider.

The following table lists the minimum supported SQL Server versions for LRS:

| SQL Server version | Minimum required servicing update |
| --- | --- |
| SQL Server 2025 (17.x) |  [SQL Server 2025 RTM (17.0.1000.7)](https://learn.microsoft.com/en-us/sql/sql-server/sql-server-2025-release-notes) |
| SQL Server 2022 (16.x) |  [SQL Server 2022 RTM (16.0.1000.6)](https://learn.microsoft.com/en-us/sql/sql-server/sql-server-2022-release-notes) | 
| SQL Server 2019 (15.x) | [SQL Server 2019 RTM (15.0.2000.5)](https://learn.microsoft.com/en-us/sql/sql-server/sql-server-2019-release-notes) |
| SQL Server 2017 (14.x) | [SQL Server 2017 RTM (14.0.1000.169)](https://learn.microsoft.com/en-us/sql/sql-server/sql-server-2017-release-notes) | 
| SQL Server 2016 (13.x) | [SQL Server 2016 RTM (13.0.1400.361)](https://learn.microsoft.com/en-us/sql/sql-server/sql-server-2016-release-notes) |
| SQL Server 2014 (12.x)| [SQL Server 2014 RTM (12.0.2000.8)](https://learn.microsoft.com/en-us/sql/sql-server/sql-server-2014-release-notes) |
| SQL Server 2012 (11.x)| [SQL Server 2012 RTM (11.0.2100.60)](https://learn.microsoft.com/en-us/sql/sql-server/sql-server-2012-release-notes) |

Reverse migration is only supported to SQL Server 2025 and SQL Server 2022 from SQL managed instances with the corresponding [update policy](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy). You can manually reverse a migration through other tools such as [native backup and restore](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/restore-database-to-sql-server), or [manually configuring a link in SSMS](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/managed-instance-link-configure-how-to-ssms).

> **Note**
> For unsupported SQL Server instances such as earlier than SQL Server 2012, or on Linux, consider using [Log Replay Service](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/log-replay-service-overview) directly to migrate to Azure SQL Managed Instance.
