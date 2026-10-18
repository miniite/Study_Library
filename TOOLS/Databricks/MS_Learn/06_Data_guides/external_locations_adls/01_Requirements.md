---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/external_locations_adls/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-adls"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to an Azure Data Lake Storage Gen2 (ADLS Gen2) external location - Requirements

[← overview](<_index.md>) · [Create a storage credential that accesses ADLS Gen2 →](<02_Create_a_storage_credential_that_a.md>) · section 1/4 of [Connect to an Azure Data Lake Storage Gen2 (ADLS Gen2) external location](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to use Unity Catalog to connect to an Azure Data Lake Storage Gen2 external location from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-adls](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-adls); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Azure Databricks:

- Azure Databricks workspace enabled for Unity Catalog.
- `CREATE STORAGE CREDENTIAL` privilege on the Unity Catalog metastore attached to the workspace. Account admins and metastore admins have this privilege by default.
- `CREATE EXTERNAL LOCATION` privilege on both the Unity Catalog metastore and the storage credential referenced by the external location. Metastore admins and workspace admins have this privilege by default.

In your Azure account:

- An ADLS Gen2 storage account and container. To avoid egress charges, this should be in the same region as the workspace you want to access the data from.

  - External location paths must contain only standard ASCII characters (letters `A–Z`, `a–z`, digits `0–9`, and common symbols like `/`, `_`, `-`).
  - Azure Data Lake Storage storage accounts that you use as external locations must have a hierarchical namespace.
  - You cannot use Azure storage containers with immutability (WORM - Write Once, Read Many) policies enabled as external locations. Unity Catalog requires DELETE permissions on storage containers, which immutability policies prevent. For more information about immutability policies, see [Configure immutability policies for containers](https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-policy-configure-container-scope).
  - If public network access is disabled on the storage account, you must enable the **Allow Azure trusted services** option to allow Azure Databricks to connect to the storage account. You can configure this setting using the Azure CLI:

    ```bash
    # Check current network rule set
    az storage account show --name <storage_account_name> --resource-group <resource_group_name> --query "networkRuleSet"

    # Set bypass for Azure Services
    az storage account update \
      --name <storage_account_name> \
      --resource-group <resource_group_name> \
      --bypass AzureServices
    ```
- Permission to create an access connector for Azure Databricks in your Azure subscription. To do this, you must be a `Contributor` or `Owner` of an Azure resource group.
- Permission to modify the access policy for the storage account. To do this, you must be the owner or a user with the `User Access Administrator` Azure RBAC role on your storage account.
