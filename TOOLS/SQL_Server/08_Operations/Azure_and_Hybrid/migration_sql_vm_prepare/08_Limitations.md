---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migration_sql_vm_prepare/08_Limitations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare environment for a SQL VM migration - SQL Server migration in Azure Arc - Limitations

[← Validate your SQL Server VM storage access](<07_Validate_your_SQL_Server_VM_storag.md>) · [overview ↑](<_index.md>) · section 8/8 of [Prepare environment for a SQL VM migration - SQL Server migration in Azure Arc](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Prepare your SQL Server instance enabled by Azure Arc for migration to SQL Server on Azure VMs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Consider the following limitations when you migrate your SQL Server databases to SQL Server on Azure VMs through the Azure portal:
- If you migrate a single database, you must place the database backups in a flat-file structure inside a database folder (including container root folder). You can't nest these folders, as nesting isn't supported.
- If you migrate multiple databases using the same Azure Blob Storage container, you must place backup files for different databases in separate folders inside the container.
- You can't overwrite existing databases in your target SQL Server on an Azure VM using DMS.
- SQL Server migration doesn't support configuring high availability and disaster recovery on your target to match source topology.
- The following server objects aren't supported:
   - SQL Server Agent jobs
   - Credentials
   - SQL Server Integration Services (SSIS) packages
   - Server audit
- You can't use an existing self-hosted integration runtime created from Azure Data Factory (ADF) for database migrations with DMS.
- VMs with target versions of SQL Server 2008 and older aren't supported when migrating to SQL Server on an Azure VM.
- Registration with the SQL IaaS Agent extension is required for migration. The extension only supports a default instance or single named instance.
- You can migrate a maximum of 100 databases to the same Azure VM as the target using one or more migrations simultaneously. Moreover, once a migration with 100 databases finishes, wait for at least 30 minutes before starting a new migration to the same SQL Server on an Azure VM as the target. Also, every migration operation (start migration, cutover) for each database takes a few minutes sequentially. For example, to migrate 100 databases, it might take approximately 200 (2 x 100) minutes to create the migration queues and approximately 100 (1 x 100) minutes to cutover all 100 databases (excluding backup and restore timing). Therefore, the migration becomes slower as the number of databases increases. You should either schedule a longer migration window in advance based on rigorous migration testing, or partition large numbers of databases into batches when migrating them to SQL Server on an Azure VM.
- Apart from configuring the Networking/Firewall of your Azure Storage account to allow your VM to access backup files, you also need to configure the Networking/Firewall of your SQL Server on an Azure VM to allow outbound connection to your storage account.
- You need to keep the target Azure VM powered on while the SQL Server migration is in progress. Also, when creating a new migration, failover or cancel any migrations that are in progress migration.
- Migrating from a SQL Server failover cluster instance (FCI) is not currently supported.

## Next step

> [!div class="nextstepaction"]
> [Migrate to SQL Server on Azure VMs](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-sql-server-on-azure-vms)

## Related content

- [SQL Server migration in Azure Arc Overview](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-overview)
- [SQL Server enabled by Azure Arc](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/overview)
- [Migration experience feedback directly to the product group](https://aka.ms/arc-migrations-feedback)
