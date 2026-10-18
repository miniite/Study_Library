---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migrate_to_azure_sql_managed_instance_trouble/04_New_databases_unavailable_in_the_A"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot issues when migrating to Azure SQL Managed Instance - New databases unavailable in the Azure portal

[← View Azure activity log for migration issues](<03_View_Azure_activity_log_for_migrat.md>) · [Managed Instance link migration issues →](<05_Managed_Instance_link_migration_is.md>) · section 4/7 of [Troubleshoot issues when migrating to Azure SQL Managed Instance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to troubleshoot common issues when migrating SQL Server databases to Azure SQL Managed Instance using SQL Server migration in Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Recently added databases to your SQL Server instance might not be immediately visible in the Azure portal when trying to select databases for migration. This is because it takes about an hour for the Arc agent to auto-refresh the database list. 

To work around this issue, you can restart the Arc service to trigger an immediate refresh of the database list. 

On Windows, use the following command in an elevated command prompt on the server that hosts your SQL Server instance:

```cmd
Restart-Service himds
Restart-Service gcarcservice
Restart-Service extensionservice
```

Wait for the services to restart, and then use the following command to verify the service is running with the following command:

```cmd
& "$env:ProgramW6432\AzureConnectedMachineAgent\azcmagent.exe" show
```

On Linux servers, use the following command in an elevated terminal:

```bash
sudo systemctl restart himdsd
sudo systemctl restart gcad
sudo systemctl restart extd
```

Wait for the services to restart, and then use the following command to verify the service is running with the following command:

```bash
azcmagent show
```

Go to the **Databases** page in the Azure portal for your [SQL Server instance](https://portal.azure.com/#servicemenu/SqlAzureExtension/AzureSqlHub/SqlServerInstance), and select **Refresh** to see the newly added databases. You can now select these new databases for migration.
