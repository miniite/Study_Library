---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_blob_storage/03_Linked_service_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-blob-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Azure Blob Storage by using Azure Data Factory or Azure Synapse Analytics - Linked service properties

[← Create an Azure Blob Storage linked service using UI](<02_Create_an_Azure_Blob_Storage_linke.md>) · [Linked service properties - Anonymous authentication →](<04_Linked_service_properties_Anonymou.md>) · section 3/20 of [Copy and transform data in Azure Blob Storage by using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/20)** - Learn how to copy data to and from Blob storage, and transform data in Blob storage using Azure Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-blob-storage](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-blob-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This Blob storage connector supports the following authentication types. See the corresponding sections for details.

- [Anonymous authentication](#anonymous-authentication)
- [Account key authentication](#account-key-authentication)
- [Shared access signature authentication](#shared-access-signature-authentication)
- [Service principal authentication](#service-principal-authentication)
- [System-assigned managed identity authentication](#managed-identity)
- [User-assigned managed identity authentication](#user-assigned-managed-identity-authentication)

>**Note**
>- If you want to use the global Azure integration runtime to connect to your Blob storage by applying the **Allow trusted Microsoft services to access this storage account** option enabled on Azure Storage firewall, you must use [managed identity authentication](#managed-identity). For more information about the Azure Storage firewalls settings, see [Configure Azure Storage firewalls and virtual networks](https://learn.microsoft.com/en-us/azure/data-factory/../storage/common/storage-network-security).
>- When you use PolyBase or COPY statement to load data into Azure Synapse Analytics, if your source or staging Blob storage is configured with an Azure Virtual Network endpoint, you must use managed identity authentication as required by Azure Synapse. See the [Managed identity authentication](#managed-identity) section for more configuration prerequisites.

>**Note**
>Azure HDInsight and Azure Machine Learning activities only support authentication that uses Azure Blob Storage account keys.
