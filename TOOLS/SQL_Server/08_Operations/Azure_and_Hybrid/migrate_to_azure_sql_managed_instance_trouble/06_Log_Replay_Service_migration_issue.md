---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migrate_to_azure_sql_managed_instance_trouble/06_Log_Replay_Service_migration_issue"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot issues when migrating to Azure SQL Managed Instance - Log Replay Service migration issues

[← Managed Instance link migration issues](<05_Managed_Instance_link_migration_is.md>) · [Contact Microsoft →](<07_Contact_Microsoft.md>) · section 6/7 of [Troubleshoot issues when migrating to Azure SQL Managed Instance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to troubleshoot common issues when migrating SQL Server databases to Azure SQL Managed Instance using SQL Server migration in Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section lists common issues you might encounter when migrating by using Log Replay Service (LRS):
- [Unable to list directories in Azure Blob Storage](#unable-to-list-directories-in-azure-blob-storage)
- [No results were found in directory](#no-results-were-found-in-directory)
- [Check file restoration status](#check-file-restoration-status)
- [Error 2009 - Managed identity is not set up properly](#error-2009---managed-identity-is-not-set-up-properly)
- [Troubleshoot migration with DMS](#troubleshoot-migration-with-dms)
- [Delete migration jobs](#delete-migration-jobs)

### Unable to list directories in Azure Blob Storage

If you see the error message that you're `Unable to list directories` when selecting a directory on the **New Data Migration** page in the Azure portal, then the user currently logged into the portal doesn't have the **Storage Blob Data Reader** role assigned to the storage account. [Grant user access to the storage account](<../migration_sql_mi_prepare_log_replay_service/04_Grant_permissions_to_Azure_Blob_St.md#grant-user-access-to-the-storage-account>) to resolve the issue.

### No results were found in directory

If you see the message that `No results were found in directory` when selecting a directory on the **New Data Migration** page in the Azure portal, there's no database backup available within the Azure Blob storage container. To resolve this issue, upload a full database backup to Azure Blob storage.

### Check file restoration status

To check how many files were detected, queued, skipped, or were unrestorable during the migration, use the **Monitor and cutover** page in the Azure portal. After a migration starts, go to the **Monitor and cutover** page, and then select the database you're migrating to open migration details for that database.

### Error 2009 - Managed identity is not set up properly

If your migration starts successfully but then fails with the error `2009 - managed identity is not set up properly`, the primary identity for the managed instance doesn't have the **Storage Blob data Reader** permission assigned to the Azure Blob storage account. [Grant managed identity access to the storage account](<../migration_sql_mi_prepare_log_replay_service/04_Grant_permissions_to_Azure_Blob_St.md#grant-managed-identity-access-to-the-storage-account>) to resolve the issue. Verify that the appropriate identity (either the default managed identity or a user-defined custom identity) has the required permissions, or that the identity didn't change since permissions were granted originally. If the identity changed, grant appropriate permissions to the new identity to resolve the issue.

### Troubleshoot migration with DMS

Starting an LRS migration job in Azure Arc automatically creates a Database Migration Service (DMS) migration job so you can use **Azure Database Migration Service** in the Azure portal to see additional details about the migration job.

To view LRS migration job details in DMS, follow these steps:
1. Go to [Azure Database Migration Service](https://portal.azure.com/#view/Microsoft_Azure_DMS/DmsCenterMenuBlade.MenuView/~/getstarted) in the Azure portal.
1. Select **All resources** and then select the DMS migration job associated with your LRS migration to open the migration details page:

   ![Screenshot of the DMS all resources page in the Azure portal.](<../../../_media/azure_database_migration_service_f14132.png>)

1. On the migration details page, select **Monitor migrations** to see the status of the databases migrated for a particular instance using LRS. Select **Successful**, **Canceled**, or **Error** to see more details on the status.

   Another way to access this page is through the Azure Database Migration Service resource added to the resource group that contains the target SQL Managed Instance after a migration is started through Azure Arc.

### Delete migration jobs

LRS migration jobs stay on the **Monitor and cutover** page for 28 days after they finish (either successfully or failed). You can manually delete the jobs if you want to clear them from the monitoring page sooner.

To manually delete the jobs, go to the [DMS migration job associated with your LRS migration](#troubleshoot-migration-with-dms) as described in the previous section. Select the migration job you want to delete, then use the **Delete** trash can button to delete the job. Confirm by selecting "Check this box to confirm deleting". This action clears the jobs from the **Monitor and cutover** page in Azure Arc.

## Known issues after migrating to SQL Managed Instance

Consider the following known issues after migrating to Azure SQL Managed Instance:
