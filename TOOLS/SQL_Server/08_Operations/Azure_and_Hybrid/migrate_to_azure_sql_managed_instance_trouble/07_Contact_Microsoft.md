---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migrate_to_azure_sql_managed_instance_trouble/07_Contact_Microsoft"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot issues when migrating to Azure SQL Managed Instance - Contact Microsoft

[← Log Replay Service migration issues](<06_Log_Replay_Service_migration_issue.md>) · [overview ↑](<_index.md>) · section 7/7 of [Troubleshoot issues when migrating to Azure SQL Managed Instance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to troubleshoot common issues when migrating SQL Server databases to Azure SQL Managed Instance using SQL Server migration in Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can contact Microsoft to open a support ticket with an issue you're having or to provide feedback directly to the product group.

### Contact support

Use <https://aka.ms/azure-support> to go to the **Help + support** page in the Azure portal, and then follow these steps to open a migration-related support ticket:

1. Select **Create a support request** to open the **Support + troubleshooting** pane.
1. Type `migration` into the text field, then select **None of the above** under **Which service are you having an issue with?**
1. From the **Select a service** dropdown list, select `SQL Server enabled by Azure Arc` and then use **Next** to proceed.
1. Select your subscription from the dropdown list.
1. Select your **SQL Server instance enabled by Azure Arc** resource from the **Resource** dropdown list and then select **Next**.
1. Select **Migration Issues** in the **Are you having one of the following issues?** tile and then select **Next**.
1. Select **Create a support request** from the top navigation bar within the **Support + troubleshooting** pane to open the support ticket form.
1. Use the following **Problem subtype** values to route your issue to the appropriate support queue:
   - **Assess**: If you're having issues with the [migration readiness assessment](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-assessment). 
   - **LRS Data Migration**: If you're having issues with a [Log Replay Service (LRS) migration](<../migration_sql_mi_prepare_log_replay_service/_index.md>).
   - **MI Link Data Migration**: If you're having issues with a [Managed Instance link migration](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-link).
   - **Monitoring and cutover**: If you're having issues monitoring the migration or with cutover.
   - **Target Provisioning**: If you're having issues provisioning the target Azure SQL Managed Instance.
1. Use **Next** to proceed through the remaining steps of the support request form, then select **Create** to submit your support request.

### Provide feedback to the product group

You can provide feedback to the product group to help improve the migration experience. Use the following link to submit your feedback:

- [Provide feedback to the product group](https://aka.ms/arc-migrations-feedback)

## Related content

- [SQL Server migration in Azure Arc Overview](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-overview)
- [Prepare environment for a Managed Instance link migration - SQL Server migration in Azure Arc](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-link)
- [Prepare environment for LRS migration - SQL Server migration in Azure Arc](<../migration_sql_mi_prepare_log_replay_service/_index.md>)
- [Migration to Azure SQL Managed Instance - SQL Server migration in Azure Arc](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance)
