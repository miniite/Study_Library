---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migrate_to_azure_sql_managed_instance_trouble/05_Managed_Instance_link_migration_is"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot issues when migrating to Azure SQL Managed Instance - Managed Instance link migration issues

[← New databases unavailable in the Azure portal](<04_New_databases_unavailable_in_the_A.md>) · [Log Replay Service migration issues →](<06_Log_Replay_Service_migration_issue.md>) · section 5/7 of [Troubleshoot issues when migrating to Azure SQL Managed Instance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn how to troubleshoot common issues when migrating SQL Server databases to Azure SQL Managed Instance using SQL Server migration in Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes some of the common issues with the Managed Instance link feature when migrating to Azure SQL Managed Instance through SQL Server migration in Azure Arc:

- [Incorrect service pack installed](#incorrect-service-pack-installed)
- [Always On availability group feature disabled](#always-on-availability-group-feature-disabled)
- [Using SQL Server 2016](#using-sql-server-2016)
- [Network connectivity issues](#network-connectivity-issues)
- [Warnings when starting Managed Instance link migration job](#warnings-when-starting-managed-instance-link-migration-job)
- [Database becomes unavailable after server restart following MI link failover](#database-becomes-unavailable-after-server-restart-following-mi-link-failover)
- [Known interoperability issue with existing links](#known-interoperability-issue-with-existing-links)
- [Detailed troubleshooting with XE Profiler](#detailed-troubleshooting-with-xe-profiler)

### Incorrect service pack installed

Make sure you have the [appropriate](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-link#supported-sql-server-versions) SQL Server service pack (SP) or cumulative update (CU) installed.

You can check for the correct version by running the following T-SQL command on your SQL Server instance:

```sql
EXEC sp_certificate_add_issuer @CERTID, N'*.database.windows.net'
```

If you get the error that SQL Server can't find the stored procedure `sp_certificate_add_issuer`, you likely don't have the proper servicing pack installed (such as the Azure Connect Feature pack). Install the necessary servicing updates and try again.

### Always On availability group feature disabled

Ensure that the [Always On availability group feature is enabled](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-link#enable-availability-groups) on your SQL Server instance. The Managed Instance link requires the Always On availability group feature to be enabled for proper functionality.

### Using SQL Server 2016

For SQL Server 2016 (13.x), you must complete the extra steps documented in [Prepare SQL Server 2016 prerequisites for the link](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/managed-instance-link-preparation-wsfc). These extra steps aren't required for SQL Server 2017 (14.x) and later versions supported by the link.

### Network connectivity issues

Successful connectivity between your SQL Server environment and Azure SQL Managed Instance is essential for the Managed Instance link feature to work. If you're having networking connectivity issues, consider the following points:

- The Managed Instance link doesn't work over a public network so the connection between your SQL Server instance and Azure SQL Managed Instance must be private, such as by using a VPN.
- You can test connectivity directly from the [Azure portal as part of the migration process](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-link#test-network-connectivity). If the connection test succeeds in the portal but the link can't be created, check the [Activity log](#view-azure-activity-log-for-migration-issues) for details of the failure. You can also [test connectivity manually](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/managed-instance-link-preparation#test-network-connectivity) by using Transact-SQL and the SQL Server Agent.
- Check for any corporate firewalls on your network. Although network connectivity can appear to work, it's possible for firewalls to block specific type of packets that SQL Server uses for distributed availability groups. Verify that firewalls aren't blocking or filtering packet types.

### Warnings when starting Managed Instance link migration job

The following warnings can appear when starting the Managed Instance link migration job. You can proceed with the migration despite these warnings:
- `Warning: Database Mirroring Endpoint does not exist`
- `Warning: Database Mirroring Endpoint is not secure with a certificate`
- `Warning: Database Mirroring Endpoint is not enabled`
- `Warning: Database Mirroring Endpoint encryption algorithm is not set to AES`

These warnings are currently a known issue, and the migration process addresses them automatically so you can proceed with the migration.

Investigate other warnings. Some warnings might require resolution on your part before you can start the migration, while some can be addressed after the migration completes.

### Database becomes unavailable after server restart following MI link failover

Your database becomes unavailable on SQL Managed Instance after a server restart following the failover of the link. This known issue occurs when you drop a link before Azure completes a full backup of the database after initial failover to SQL Managed Instance. 

The following sequence of events leads to this issue:
1. You establish a link between SQL Server and SQL Managed Instance. 
1. You fail over the link to SQL Managed Instance, so it becomes the primary replica. 
1. You drop the link - without knowing that Azure didn't complete the first full backup of the database after failover, which is necessary to ensure the database is healthy and fully functional on SQL Managed Instance.
1. The database is initially accessible and available.
1. The server is restarted, such as for maintenance, a planned failover, or due to an unexpected outage.
1. The database becomes unavailable on SQL Managed Instance after the restart.

To avoid this problem, wait for Azure to complete the first full backup of the database after failover before dropping the link. You can check the status of the backup by querying the `backupset` table in the `msdb` database on SQL Managed Instance by using the following T-SQL query:

```sql
SELECT TOP (100)
    DB_NAME(DB_ID(bs.database_name)) AS [Database Name],
    CONVERT (BIGINT, bs.backup_size / 1048576) AS [Uncompressed Backup Size (MB)],
    CONVERT (BIGINT, bs.compressed_backup_size / 1048576) AS [Compressed Backup Size (MB)],
    CONVERT (NUMERIC (20, 2),
    CASE
        WHEN bs.compressed_backup_size > 0
        THEN CONVERT (FLOAT, bs.backup_size) / CONVERT (FLOAT, bs.compressed_backup_size)
        ELSE NULL
    END
    ) AS [Compression Ratio],
    bs.is_copy_only,
    -- bs.user_name, -- Applicable only for user-initiated COPY ONLY backups.
    bs.has_backup_checksums,
    DATEDIFF(SECOND, bs.backup_start_date, bs.backup_finish_date) AS [Backup Elapsed Time (sec)],
    bs.backup_finish_date AS [Backup Finish Date],
    bmf.physical_block_size
FROM msdb.dbo.backupset AS bs WITH (NOLOCK)
     INNER JOIN msdb.dbo.backupmediafamily AS bmf WITH (NOLOCK)
         ON bs.media_set_id = bmf.media_set_id
WHERE bs.[type] = 'D'
    -- AND bs.[is_copy_only] = 1  -- If you want to filter out for user initiated COPY ONLY backups.
ORDER BY bs.backup_finish_date DESC
OPTION (RECOMPILE); -- Optimize for ad hoc execution
```

### Known interoperability issue with existing links

Configuring a link through the Azure portal for migration isn't compatible with existing links that you create manually, either through SQL Server Management Studio (SSMS) or Transact-SQL (T-SQL). If a link already exists, you can't create a new link through the Azure portal.

If a link already exists on either the SQL Server source or Azure SQL Managed Instance target, you need to perform the following steps before creating a new link between that source and target through the Azure portal:
1. Drop the link manually from SQL Managed Instance by using [Remove-AzSqlInstanceLink](https://learn.microsoft.com/en-us/powershell/module/az.sql/remove-azsqlinstancelink) or [az sql mi link delete](https://learn.microsoft.com/en-us/cli/azure/sql/mi/link#az-sql-mi-link-delete) from Azure Cloud Shell or a machine signed in with an Azure Context.
1. Drop the link manually from SQL Server by using [DROP AVAILABILITY GROUP](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-availability-group-transact-sql) with the name of the distributed availability group associated with the link.
1. Drop all link-related certificates from the SQL Server instance by using [DROP CERTIFICATE](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-certificate-transact-sql). The certificates that you need to drop typically contain the following values: `DigiKey PKI`, `Microsoft PKI`, `endpoint`, and `database.windows.net`. You can use `SELECT * FROM sys.certificates` to list all certificates on SQL Server.
1. Drop all link-related certificates from SQL Managed Instance by using [Remove-AzSqlInstanceServerTrustCertificate](https://learn.microsoft.com/en-us/powershell/module/az.sql/remove-azsqlinstanceservertrustcertificate) or [az sql mi partner-cert delete](https://learn.microsoft.com/en-us/cli/azure/sql/mi/partner-cert#az-sql-mi-partner-cert-delete) from Azure Cloud Shell or a machine signed in with an Azure Context. You can use [Get-AzSqlInstanceServerTrustCertificate](https://learn.microsoft.com/en-us/powershell/module/az.sql/get-azsqlinstanceservertrustcertificate) or [az sql mi partner-cert show](https://learn.microsoft.com/en-us/cli/azure/sql/mi/partner-cert#az-sql-mi-partner-cert-show) to list the existing authentication certificates on SQL Managed Instance.
1. The previous steps clear all link-related authentication certificates generated for a link created manually. If you're not using an existing availability group locally, consider dropping the existing database mirroring endpoint by using [DROP ENDPOINT](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-endpoint-transact-sql). You can use `SELECT * FROM sys.endpoints` to list all existing endpoints on SQL Server. You must drop the certificate associated with the endpoint before you can drop the endpoint.

### Detailed troubleshooting with XE Profiler

For detailed troubleshooting of link issues, use [XE Profiler](<../../../07_Monitoring_and_Troubleshooting/Extended_Events/use_the_ssms_xe_profiler.md>).
