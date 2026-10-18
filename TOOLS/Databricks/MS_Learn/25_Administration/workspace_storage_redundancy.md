---
id: "TOOLS/Databricks/MS_Learn/25_Administration/workspace_storage_redundancy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/workspace-storage-redundancy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change workspace storage redundancy options

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/workspace-storage-redundancy)

<!-- explainer:start -->
> **From Microsoft Learn** - Change the managed storage redundancy for an Azure Databricks workspace (LRS, GRS, ZRS, GZRS), and see which migrations are self-service or support-only.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/workspace-storage-redundancy](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/workspace-storage-redundancy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When creating a workspace, the default redundancy for the managed storage account (Databricks filesystem (DBFS) root) is set as Geo-redundant storage (GRS). Change the Azure Databricks workspace storage (DBFS) account redundancy setting after you create the workspace.

Important

Starting on March 6, 2023, new Azure Databricks workspaces use Azure Data Lake Storage storage accounts for the DBFS root. Workspaces created before March 6, 2023 used Blob Storage.

## Storage redundancy options

To see a list of supported SKUs for the DBFS storage account type used in your workspace, see the [supported redundancy options](https://learn.microsoft.com/en-us/rest/api/storagerp/srp_sku_types) for each storage account type.

Review the [replication change table](https://learn.microsoft.com/en-us/azure/storage/common/redundancy-migration) for migration requirements. Confirm that the replication type is available in your workspace's region. See [region availability documentation](https://learn.microsoft.com/en-us/azure/storage/common/redundancy-migration). If switching to a new replication type requires performing a conversion, see the related [Azure documentation](https://learn.microsoft.com/en-us/azure/storage/common/redundancy-migration) to learn how.

Note

Confirm that your region supports [ZRS](https://learn.microsoft.com/en-us/azure/storage/common/redundancy-regions-zrs) or [GZRS](https://learn.microsoft.com/en-us/azure/storage/common/redundancy-regions-gzrs) storage.

## Change the managed workspace storage redundancy option

Note

Updating workspace storage accounts is supported from API versions greater than 2022-04-01-preview.

The following table shows how to change the redundancy type for an existing workspace storage account. The available method depends on whether you migrate between zone-redundant and non-zone-redundant storage:

| Migrating from | To LRS | To GRS/RA-GRS | To ZRS | To GZRS/RA-GZRS |
| --- | --- | --- | --- | --- |
| **LRS** | N/A | Azure Portal, PowerShell, or CLI | Contact support | Contact support |
| **GRS/RA-GRS** | Azure Portal, PowerShell, or CLI | N/A | Contact support | Contact support |
| **ZRS** | Contact support | Contact support | N/A | Azure Portal, PowerShell, or CLI |
| **GZRS/RA-GZRS** | Contact support | Contact support | Azure Portal, PowerShell, or CLI | N/A |

To migrate between a non-zone-redundant type (LRS or GRS/RA-GRS) and a zone-redundant type (ZRS or GZRS/RA-GZRS) in either direction, contact the Azure support team. You can perform migrations within the same category yourself using the Azure Portal, PowerShell, or the Azure CLI.

For existing workspaces, change the replication type of DBFS in the Azure Portal, or use an [ARM template](https://learn.microsoft.com/en-us/azure/templates/microsoft.databricks/workspaces?pivots=deployment-language-arm-template).

### Change the Replication type in the Azure Portal:

1. Select the workspace to update from the Azure Databricks Portal Blade.
2. Click **Export Template** from the left-hand menu. The Portal loads the current workspace definition in JSON format.
3. Click **Deploy** on top of the screen.
4. Click **Edit Template**, search for “storageAccountSkuName”, and modify the replication type. For example:

   ```
     "storageAccountSkuName": {
              "type": "String",
              "value": "Standard_LRS"
           }
   ```
5. Click **Save**, and confirm that the Subscription, Resource group Name, Region, and Workspace name haven't changed.
6. Click **Review + Create** to deploy the change.

## FAQ

### Will there be any downtime during this change?

No. During a conversion, you can access data in your storage account with no loss of durability or availability. The Azure Storage SLA is maintained during the migration process, and there is no data loss associated with a [conversion](https://learn.microsoft.com/en-us/azure/storage/common/redundancy-migration).

### What changed on March 6, 2023?

Starting on March 6, 2023, any new workspace created will have an Azure Data Lake Storage Storage Account as its DBFS root.

### What replication types are supported for workspaces created before March 6, 2023?

Three replication types are supported: LRS, GRS and RA-GRS. Workspaces created before March 6, 2023 cannot be upgraded to ADLS Gen 2. If ADLS Gen 2 is required for DBFS, create a new workspace.

### Why should I migrate my existing workspace storage (DBFS) to Zone Redundant Storage (ZRS)?

ZRS accounts can withstand zone outages because they keep multiple copies of your data across availability zones to help keep your data secure and available.

### How do I migrate an existing workspace storage (DBFS) account to Zone Redundant Storage (ZRS)?

Please contact the Azure support team for assistance migrating to ZRS.
