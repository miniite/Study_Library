---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/storage_considerations/05_Storage_data_encryption"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Storage considerations for Azure Functions - Storage data encryption

[← Working with blobs](<04_Working_with_blobs.md>) · [Host ID considerations →](<06_Host_ID_considerations.md>) · section 5/8 of [Storage considerations for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn about the storage requirements of Azure Functions and about encrypting stored data, including important considerations for your function app instances.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Storage encrypts all data in a storage account at rest. For more information, see [Azure Storage encryption for data at rest](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/storage/common/storage-service-encryption).

By default, data is encrypted with Microsoft-managed keys. For more control over encryption keys, you can supply customer-managed keys to use for encryption of blob and file data. These keys must be present in Azure Key Vault for Functions to be able to access the storage account. To learn more, see [Encrypt your application data at rest using customer-managed keys](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/configure-encrypt-at-rest-using-cmk).

### In-region data residency

When all customer data must remain within a single region, use a storage account associated with the function app that has [in-region redundancy](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-redundancy). Also use an in-region redundant storage account with [Azure Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/durable-functions/durable-functions-azure-storage-provider#storage-account-selection).

The platform stores other platform-managed customer data only within the region when you host in an internally load-balanced App Service Environment (ASE). To learn more, see [ASE zone redundancy](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/environment/zone-redundancy#in-region-data-residency).
