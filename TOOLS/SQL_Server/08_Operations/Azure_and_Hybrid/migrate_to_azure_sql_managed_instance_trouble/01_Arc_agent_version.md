---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migrate_to_azure_sql_managed_instance_trouble/01_Arc_agent_version"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot issues when migrating to Azure SQL Managed Instance - Arc agent version

[← overview](<_index.md>) · [Migration readiness assessment issues →](<02_Migration_readiness_assessment_iss.md>) · section 1/7 of [Troubleshoot issues when migrating to Azure SQL Managed Instance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn how to troubleshoot common issues when migrating SQL Server databases to Azure SQL Managed Instance using SQL Server migration in Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you use SQL Server migration in Azure Arc, certain features require a minimum version of the Arc agent. The Arc agent is an executable that runs alongside your SQL Server instance to provide connectivity to Azure. Always keep your Arc agent version up to date to get the latest fixes and updates.

With [automatic updates](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/update) enabled, the Arc agent stays up to date automatically. However, when a new version of the Arc agent rolls out, it can take a few days for the update to reach all servers. You can speed up the process by [manually executing an on-demand Arc agent update](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/manage-configuration#upgrade-the-extension) through either the Azure portal or command line interfaces.

If you see the following error when accessing the **Database migration** pane in the Azure portal, you need to upgrade your Arc agent to a supported version:

```error-text
To enable migration and monitoring capabilities, 
please update your Azure Arc agent extension "WindowsAgentSQLServer" to the latest version.
```

## Arc agent issues

If you encounter issues with the Arc agent, such as an unhealthy extension state or a disconnected SQL Server instance, use the following extension troubleshooting guide: [Troubleshoot Azure extension for SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/troubleshoot-extension).
