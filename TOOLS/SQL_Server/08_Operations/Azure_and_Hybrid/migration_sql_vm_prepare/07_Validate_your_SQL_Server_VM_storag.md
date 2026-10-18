---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migration_sql_vm_prepare/07_Validate_your_SQL_Server_VM_storag"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare environment for a SQL VM migration - SQL Server migration in Azure Arc - Validate your SQL Server VM storage access

[← Upload backups to your Blob Storage account](<06_Upload_backups_to_your_Blob_Storag.md>) · [Limitations →](<08_Limitations.md>) · section 7/8 of [Prepare environment for a SQL VM migration - SQL Server migration in Azure Arc](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Prepare your SQL Server instance enabled by Azure Arc for migration to SQL Server on Azure VMs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Validate that your SQL Server VM can access your Blob Storage account.

First, upload any database backup, such as `full_0_0.bak`, to your Azure Blob Storage container.

Next, connect to your SQL Server VM, and run a sample test query to determine if your SQL Server VM is able to access the backup in the container.

**SAS token**

If you're using a SAS token to authenticate to your storage account, then replace the `<sastoken>` with your SAS token and run the following query on your SQL Server VM:

```sql
CREATE CREDENTIAL [https://<mystorageaccountname>.blob.core.windows.net/databases]
    WITH IDENTITY = 'SHARED ACCESS SIGNATURE',
    SECRET = '<sastoken>';

RESTORE HEADERONLY
    FROM URL = 'https://<mystorageaccountname>.blob.core.windows.net/<containername>/full_0_0.bak';
```

**Managed identity**

If you're using a managed identity to authenticate to your storage account, then update the `CREATE CREDENTIAL` with your storage account URL, and run the following sample query on your SQL Server VM:

```sql
CREATE CREDENTIAL [https://<mystorageaccountname>.blob.core.windows.net/<containername>]
    WITH IDENTITY = 'MANAGED IDENTITY';

RESTORE HEADERONLY
    FROM URL = 'https://<mystorageaccountname>.blob.core.windows.net/<containername>/full_0_0.bak';
```

---

## Register SQL Server VMs with the SQL IaaS Agent extension

If your target SQL Server VM already exists, you must [register it with the SQL IaaS Agent extension](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/sql-agent-extension-manually-register-single-vm) before you can select it as a migration target in the Azure portal. If your target SQL Server VM doesn't exist yet, you can provision a new one during the migration process, and it will be automatically registered with the SQL IaaS Agent extension.
