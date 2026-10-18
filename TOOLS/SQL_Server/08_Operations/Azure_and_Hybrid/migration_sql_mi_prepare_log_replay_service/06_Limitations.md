---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migration_sql_mi_prepare_log_replay_service/06_Limitations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare environment for LRS migration - SQL Server migration in Azure Arc - Limitations

[← Upload backups to your Blob Storage account](<05_Upload_backups_to_your_Blob_Storag.md>) · [overview ↑](<_index.md>) · section 6/6 of [Prepare environment for LRS migration - SQL Server migration in Azure Arc](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Prepare your SQL Server instance enabled by Azure Arc for migration to Azure SQL Managed Instance by using the Log Replay Service.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The limitations of [LRS](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/log-replay-service-migrate#limitations) apply to migrations through the Azure portal.

Migrating from a SQL Server failover cluster instance (FCI) isn't currently supported.

### Limitations when migrating to the Business Critical service tier

When migrating to a SQL Managed Instance in the **Business Critical** service tier, consider the following limitations:

- When migrating large databases, you might experience considerable downtime because databases are unavailable after cutover while they're seeded to secondary replicas of the **Business Critical** service tier. Workarounds are listed in the [longer cutover](#longer-cutover-in-the-business-critical-service-tier) section.
- Migration automatically restarts from the beginning if unplanned failover, system update, or security patch interrupts the migration. This limitation makes it difficult to plan a predictable migration without last minute surprises.

> **Important**
> These limitations only apply when migrating to Azure SQL Managed Instance in the **Business Critical** service tier, and not to the **General Purpose** service tier.

#### Longer cutover in the Business Critical service tier

If you're migrating to a SQL Managed Instance in the **Business Critical** service tier, account for the delay in bringing the databases online on the primary replica while they're seeded to the secondary replicas. This delay is especially true for larger databases.

Migrating to a SQL Managed Instance in the **Business Critical** service tier takes longer to complete than in the General Purpose service tier. After cutover to Azure completes, databases are unavailable until they're seeded from the primary replica to the three secondary replicas. The seeding process can take a prolonged amount of time depending on your database size. The larger the database, the longer seeding to the secondary replicas takes - up to several hours, potentially.

If it's important that databases are available as soon as cutover completes, consider the following workarounds:

- Migrate to the General Purpose service tier first, then upgrade to the **Business Critical** service tier. Upgrading your service tier is an online operation that keeps your databases online until a short failover as the final step of the upgrade operation.
- Use the [Managed Instance link](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-link) for an online migration to a **Business Critical** instance without having to wait for databases to be available after the cutover.

Monitoring the migration through the Azure portal is available only to SQL Server instances that meet monitoring [licensing requirements](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/sql-monitoring#prerequisites).

## Troubleshoot common issues

To troubleshoot common issues when migrating to Azure SQL Managed Instance, see [Troubleshoot migration issues](<../migrate_to_azure_sql_managed_instance_trouble/_index.md>).

## Next step

> [!div class="nextstepaction"]
> [Migrate to Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance)

## Related content

- [SQL Server migration in Azure Arc Overview](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-overview)
- [Prepare environment for a Managed Instance link migration - SQL Server migration in Azure Arc](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-link)
- [SQL Server enabled by Azure Arc](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/overview)
- [Migration experience feedback directly to the product group](https://aka.ms/arc-migrations-feedback)
