---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/cloud_storage/04_Best_practices_for_Azure_cloud_sto"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to cloud object storage using Unity Catalog - Best practices for Azure cloud storage with Unity Catalog

[← How does Unity Catalog govern access to cloud storage?](<03_How_does_Unity_Catalog_govern_acce.md>) · [overview ↑](<_index.md>) · section 4/4 of [Connect to cloud object storage using Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how Unity Catalog uses cloud object storage and how to access cloud storage from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks requires using Azure Data Lake Storage as the Azure storage service for data that is processed in Azure Databricks using Unity Catalog governance. Azure Data Lake Storage enables you to separate storage and compute costs and take advantage of the fine-grained access control provided by Unity Catalog. If data is stored in OneLake (the Microsoft Fabric data lake) and processed by Databricks (bypassing Unity Catalog), you may incur bundled storage and compute costs. If bundled, this can lead to costs that are approximately 2x higher for reads and 2.6x higher for writes compared to Azure Data Lake Storage Premium Tier for storing, reading, and writing data. Azure Blob Storage is also incompatible with Unity Catalog. Databricks recommends using the pay-as-you-go pricing model for Fabric, giving you more flexibility with storage and compute options.

| Feature | Azure Blob Storage | Azure Data Lake Storage | OneLake |
| --- | --- | --- | --- |
| Supported by Unity Catalog | X | ✓ | X |
| Requires additional Fabric capacity purchase | X | X | ✓ |
| Supported operations from external engines | - Read - Write | - Read - Write | - Read - Write   When using a bundled compute/storage pricing model, reads incur up to 2x the cost compared to reading data from Azure Data Lake Storage, and writes incur up to 2.6x the cost compared to writing data to Azure Data Lake Storage Premium Tier. For details, see the [OneLake documentation](https://learn.microsoft.com/en-us/fabric/onelake/onelake-consumption#transactions). |
| Deployment | Regional | Regional | Global |
| Authentication | Entra ID Shared Access Signature | Entra ID Shared Access Signature | Entra ID |
| Storage events | ✓ | ✓ | X |
| Soft delete | ✓ | ✓ | ✓ |
| Access control | RBAC | RBAC, ABAC, ACL | RBAC (Table/folder only, shortcut ACLs not supported) |
| Encryption keys | ✓ | ✓ | X |
| Access tiers | Online archive | Hot, cool, cold, archive | Hot only |

## Next steps

- [Create a storage credential that accesses ADLS Gen2](<../external_locations_adls/_index.md>)
- [Connect to an AWS S3 external location (read-only)](<../s3_external_location_manual/_index.md>)
- [Connect to a Cloudflare R2 external location](<../external_locations_r2/_index.md>)
- [Specify a managed storage location in Unity Catalog](<../managed_storage.md>)
- [Manage storage credentials](<../manage_storage_credentials/_index.md>)
- [Manage external locations](<../manage_external_locations/_index.md>)
